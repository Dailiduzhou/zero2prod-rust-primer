# Cargo 与工程骨架

在 Go 里，你用 `go build`、`go test`、`go fmt`，模块信息写在 `go.mod`。Rust 把这些统一收进一个工具：**Cargo**。项目清单是 `Cargo.toml`，锁文件是 `Cargo.lock`（对应 `go.sum`，但记录的是完整依赖树）。

本章对应 Stage 01 的 `Cargo.toml` 和目录结构。

## 1.1 七条命令走天下

| 命令 | Go 对照 | 说明 |
| :--- | :--- | :--- |
| `cargo check` | `go build` 的快速版 | 只做类型检查不产出二进制，写代码时用得最多 |
| `cargo build` | `go build` | 编译出 debug 二进制，加 `--release` 产出优化版 |
| `cargo run` | `go run .` | 编译并运行二进制目标 |
| `cargo test` | `go test ./...` | 编译并运行单元测试与集成测试 |
| `cargo fmt` | `gofmt` | 格式化；CI 里用 `cargo fmt --all -- --check` 做门禁 |
| `cargo clippy` | `golangci-lint` | 官方静态检查，`-D warnings` 表示警告即错误 |
| `cargo doc --open` | `godoc` | 生成并在浏览器打开本项目的 HTML API 文档 |

`Cargo.toml` 里最基础的两段：

```toml
[package]
name = "zero2prod"
version = "0.1.0"
edition = "2021"

[dependencies]
actix-web = "4"
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }

[dev-dependencies]
reqwest = { version = "0.12", default-features = false, features = ["rustls-tls"] }
```

- `edition = "2021"`：Rust 的「语言版本」。Rust 保证向后兼容，edition 只是让你**显式选择**启用哪一批新语法，不是 Go 1.x 那种升级。
- `[dependencies]`：生产依赖，会编译进最终二进制。
- `[dev-dependencies]`：**仅测试和示例可用**的依赖。Stage 01 的 HTTP 客户端 `reqwest` 只服务于集成测试，不会打进生产二进制——类似 Go 里只在 `_test.go` 中 import 的包，但这里是在清单层面显式隔离。

## 1.2 `[lib]` + `[[bin]]`：为什么要拆成库和二进制

Stage 01 的目录长这样：

```text
src/
├── lib.rs        # 库入口：pub mod routes; pub mod startup;
├── main.rs       # 二进制入口：只有绑定端口 + run(listener)?.await
├── routes/
│   ├── mod.rs
│   └── health_check.rs
└── startup.rs
tests/
└── api/
    ├── main.rs       # 集成测试聚合入口
    ├── helpers.rs
    └── health_check.rs
```

这对应 Go 的 `cmd/server/main.go` + `internal/` 结构：**业务逻辑在库中，`main` 极薄**。在 Rust 里这不是风格偏好，而是硬性要求——看下面的实验。

### 实验：只有二进制的项目，集成测试会发生什么

新建一个只有 `main.rs` 的项目，把函数写在里面：

```rust
// src/main.rs
pub fn health_check() -> u16 {
    200
}

fn main() {
    println!("{}", health_check());
}
```

然后写集成测试 `tests/api.rs`：

```rust,ignore
use onlybin::health_check;

#[test]
fn health_check_works() {
    assert_eq!(health_check(), 200);
}
```

`cargo test` 直接失败：

```text
error[E0432]: unresolved import `onlybin`
 --> tests/api.rs:1:5
  |
1 | use onlybin::health_check;
  |     ^^^^^^^ use of unresolved module or unlinked crate `onlybin`
```

**原因**：`tests/` 目录下的集成测试，是以「外部调用方」身份链接**库目标**的独立 crate。二进制目标（`main.rs`）根本不是一个可以被 import 的库，所以 `use onlybin::...` 无处可寻。

**修复**：把 `health_check` 挪进 `src/lib.rs`，`main.rs` 改为 `use onlybin::health_check;` 调用库。这就是 Stage 01 把装配逻辑放进 `src/startup.rs`、由 `lib.rs` 暴露的原因——`main.rs` 和 `tests/` 复用**同一份**代码。

### Cargo 的目标（target）规则速记

| 路径 | 目标类型 | 谁能 import |
| :--- | :--- | :--- |
| `src/lib.rs` | 库，crate 名 = 包名 | `main.rs`、`tests/`、其他 crate |
| `src/main.rs` | 默认二进制 | 谁都 import 不了 |
| `src/bin/*.rs` | 额外二进制 | 谁都 import 不了 |
| `tests/*.rs` | 每个文件编译成一个独立测试二进制 | 只能 import 本包库目标与外部依赖 |

## 1.3 集成测试的「单二进制聚合」技巧

注意 Stage 01 的测试不是 `tests/health_check.rs`，而是 `tests/api/main.rs` + 子模块：

```rust,ignore
// tests/api/main.rs
mod health_check;
mod helpers;
```

原因在上一张表最后一行：**`tests/` 根目录下的每个 `.rs` 都会独立编译链接成一个测试二进制**。用例一多，重复链接非常慢。把所有用例收进 `tests/api/` 子目录、用一个 `main.rs` 聚合，Cargo 就只链接一次。`tests/api/` 里的文件是普通模块，不会被当成独立测试目标。

## 1.4 回到 Stage 01

现在重读 Stage 01 的 `Cargo.toml` 和 `src/main.rs`，你应该能回答：

- 为什么 `reqwest` 放在 `[dev-dependencies]`？
- 为什么 `main.rs` 里只有两行逻辑，而不是把 `HttpServer` 的装配写在里面？

## 动手练习

1. 用 `cargo new demo` 建一个新项目，把 `src/main.rs` 里的逻辑拆成 `src/lib.rs` + 薄 `main.rs`，再写一个 `tests/` 集成测试调用库函数，跑通 `cargo test`。
2. 故意在 `src/lib.rs` 里写 `let x: u16 = "8000";`，分别运行 `cargo check` 与 `cargo build`，体会前者「只检查不产出」的速度差异。
