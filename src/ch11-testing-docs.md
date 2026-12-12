# 测试与文档

Stage 01 第一天就把测试和文档设为 CI 门禁，这一章讲清它们涉及的语法与工具约定：测试写在哪、断言宏怎么用、`//!` 和 `///` 与普通注释有何不同。

## 11.1 两种测试位置

| 位置 | 名称 | 能测什么 | Go 对照 |
| :--- | :--- | :--- | :--- |
| 源码文件内 `#[cfg(test)] mod tests` | 单元测试 | 本模块的私有实现 | 同包 `_test.go` |
| `tests/` 目录 | 集成测试 | 库对外的公共 API，以外部调用方视角 | `package xxx_test` 外部测试包 |

Stage 01 只用后者，而且是**黑盒**：通过真实 HTTP 请求验证契约，不 import 任何路由内部实现。好处是换框架（actix-web → axum）时测试一行不改。

集成测试的目录聚合技巧（`tests/api/main.rs` + 子模块）已在第 1 章讲过，不再重复。

## 11.2 测试函数与断言宏

```rust,ignore
#[test]                       // 普通同步测试
fn two_plus_two() {
    assert_eq!(2 + 2, 4);
}

#[tokio::test]                // 异步测试：自带 tokio 运行时
async fn health_check_works() {
    // ...
}
```

三个最常用宏（它们不是函数，结尾带 `!`）：

```rust,ignore
assert!(response.status().is_success());          // 条件为假则 panic
assert_eq!(Some(0), response.content_length());   // 左右必须相等，否则 panic 并打印双方
assert_ne!(a, b);                                  // 左右必须不等
```

`assert_eq!` / `assert_ne!` 要求左右类型实现 `PartialEq` 和 `Debug`（第 9 章的 E0369 实验）；标准库类型都满足。

每个断言都可以追加自定义失败信息：

```rust,ignore
assert!(response.status().is_success(), "health check should return 2xx");
```

### AAA：Arrange / Act / Assert

Stage 01 测试的分段注释不是装饰，而是约定：

```rust,ignore
#[tokio::test]
async fn health_check_works() {
    // Arrange：启动隔离服务、准备客户端
    let app = spawn_app().await;
    let client = reqwest::Client::new();

    // Act：执行被测行为（发真实请求）
    let response = client
        .get(format!("{}/health_check", app.address))
        .send()
        .await
        .expect("Failed to execute request.");

    // Assert：只断言对外契约（状态码、响应体）
    assert!(response.status().is_success());
    assert_eq!(Some(0), response.content_length());
}
```

两个细节现在都能解释：`.expect(...)` 而不是 `unwrap()`，失败信息更友好（第 8 章）；`assert_eq!(Some(0), ...)` 比较 `Option<u64>`（第 7 章）。

`cargo test` 默认**并发**执行用例，所以 `spawn_app` 绑定端口 `0` 让操作系统分配空闲端口——测试隔离不依赖任何全局约定。

## 11.3 文档注释：//! 与 ///

Rust 有三种注释，前两种会被 `cargo doc` 收进 API 文档：

```rust,ignore
//! 模块级文档：说明这个文件/模块整体的职责。
//! 出现在文件顶部（或 mod 块内部开头）。

/// 项级文档：说明紧随其后的函数、结构体等的契约。
/// 支持 Markdown，可以写代码示例。
pub async fn health_check() -> HttpResponse {
    HttpResponse::Ok().finish()
}

// 普通注释：只在源码里可见，不进文档。
```

想看看成熟的 Rustdoc 文档长什么样，推荐打开 docs.rs 上的 [serde 文档](https://docs.rs/serde)：crate 级总览（来自 `//!`）、每个公开项的契约说明（来自 `///`）、内嵌的可运行示例，都由同一套 `cargo doc` 工具链生成。docs.rs 为几乎所有已发布的 crate 托管这样的文档。

![docs.rs 上的 serde_json 文档首页](images/doc-serde-json.png)

Go 的 `godoc` 约定是「注释以标识符开头、写在声明上方」；Rust 用专门的注释语法把文档和普通注释在**词法层面**分开，文档内容支持完整 Markdown（标题、表格、链接、代码块）。

### 实验：坏掉的文档链接会被 CI 拦下

文档里可以用 `` [`路径`] `` 链接到其他 API。写错了路径，普通构建不报错，但 rustdoc 会警告——而 Stage 01 的 CI 用 `RUSTDOCFLAGS="-D warnings"` 把警告升级为错误：

```rust,ignore
/// 启动服务，详见 [`startup::run`]。   // 但当前作用域里没有 startup 模块
pub fn run() {}
```

```text
error: unresolved link to `startup::run`
 --> src/lib.rs:3:15
  |
3 | /// 启动服务，详见 [`startup::run`]。
  |                      ^^^^^^^^^^^^ no item named `startup` in scope
  |
  = note: `-D rustdoc::broken-intra-doc-links` implied by `-D warnings`
```

修复：改成真实存在的路径，或不用方括号链接语法、改写普通行内代码。这也解释了 Stage 01 源码里为什么 `startup.rs` 的文档写的是 [`TcpListener`] 和 [`Server`]——它们都被 `use` 进了当前作用域，链接可解析。

## 11.4 提交前四件套

```bash
cargo fmt --all -- --check                  # 格式不合规即失败
cargo clippy --all-targets -- -D warnings   # 静态检查，警告即错误
cargo test                                  # 全部测试
RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --open   # 文档检查并预览
```

对应 Stage 01 的 CI 流水线。本地全绿，推送基本就绿。

## 动手练习

1. 完成 Stage 01 的 `GET /ping` 练习：新路由 + `///` 契约文档 + 黑盒测试，跑通四件套后在浏览器文档里搜到你的 `ping`。
2. **坏文档链接实验**：在完成练习 1 的 `src/routes/ping.rs` 基础上，把文档注释换成下面这样（链接指向不存在的 `ResponseBody`），运行 `RUSTDOCFLAGS="-D warnings" cargo doc --no-deps` 观察报错，再修复：

   ```rust,ignore
   //! Ping 连通性测试端点。

   use actix_web::HttpResponse;

   /// `GET /ping` 连通性端点：返回 `200 OK` 与纯文本 `"pong"`。
   ///
   /// 响应体格式详见 [`ResponseBody`]。
   pub async fn ping() -> HttpResponse {
       HttpResponse::Ok().body("pong")
   }
   ```
