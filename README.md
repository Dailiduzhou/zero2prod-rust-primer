# Rust 语法热身：跟着 Stage 01 学

以 [zero2prod](https://github.com/LukeMathWalker/zero-to-production) 项目 Stage 01（最小 Web 服务骨架）为素材的 Rust 最小语法书，面向有 Go 基础、Rust 零基础的读者。

风格上混合《The Rust Programming Language》的概念讲解与 Rust by Example 的例子驱动：每个语法点都从 Stage 01 真实代码切入，用最小例子讲规则，再贴出**真实采集的编译器报错**（`rustc 1.99.1`）逐行解读、修复，最后回到工程代码。

## 本地构建与阅读

```bash
# 安装 mdbook（二选一）
brew install mdbook
cargo install mdbook

# 构建静态站点到 book/
mdbook build

# 编译并运行书中标注为可运行的代码示例（故意写错的示例已标 ignore，会被跳过）
mdbook test

# 本地预览（自动重新构建，默认 http://localhost:3000）
mdbook serve --open
```

## CI/CD

- **CI**（`.github/workflows/ci.yml`）：每次 Push / PR 自动执行 `mdbook build` + `mdbook test`，保证站点可构建、书中可运行示例全部通过编译与运行检查。
- **CD**（`.github/workflows/deploy.yml`）：推送到 `main` 时自动构建并部署到 **GitHub Pages**。首次使用前，在仓库 **Settings → Pages → Build and deployment → Source** 中选择 **GitHub Actions**；部署地址可从 Actions 运行记录的 `deploy` 步骤输出中获取。

## 内容地图

| 章节 | 语法点 |
| :--- | :--- |
| 导读 | 编译器报错阅读法 |
| 01 | Cargo 工作流、`[lib]`+`[[bin]]`、`tests/` 组织 |
| 02 | `let` / `let mut`、类型推断、表达式与分号、遮蔽 |
| 03 | 所有权 Move、Copy、`&T` / `&mut T`、`drop` |
| 04 | `String` 与 `&str`、`format!`、拼接的所有权 |
| 05 | 结构体、`impl`、三种 `self`、字段可见性 |
| 06 | `mod` / `pub` / `use` / `pub use`、crate 路径 |
| 07 | `enum`、穷尽 `match`、`Option<T>` |
| 08 | `Result<T, E>`、`?` 错误传播、`unwrap` / `expect` |
| 09 | 闭包与捕获、工厂闭包、trait 直觉、`#[derive]` |
| 10 | `async` / `.await`、`#[tokio::main]`、`tokio::spawn` |
| 11 | 测试位置与断言宏、`//!` / `///` 文档、CI 四件套 |
| 附录 A | 编译器报错与 panic 速查表 |

刻意不讲：生命周期标注、智能指针、`unsafe`、手写宏、`Future` 底层原理——它们属于后续 Stage。

## 许可

与 zero2prod 上游一致，MIT / Apache-2.0 双协议。
