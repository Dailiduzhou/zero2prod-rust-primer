# 异步够用版

Stage 01 全链路都是异步的：`async fn main`、`pub async fn health_check`、`#[tokio::test]`、`.await` 遍布测试代码。本章的目标**只是让你会读会写这些代码**，不碰 `Future` / `Pin` / `Poll` 的底层原理（Stage 08–10 再深入）。

## 10.1 心智模型：async 定义任务，await 等待完成

Go 的并发靠 `go fn()` 起 goroutine，阻塞 I/O 由运行时悄悄调度。Rust 的模型更显式：

- `async fn` 定义的是一个**不会自己跑起来的任务**。调用它得到的不是结果，而是一个「未来会产出结果」的对象（future）；
- `.await` 才是「等它完成，把结果给我」，只能写在 `async` 上下文里；
- 需要一个**运行时（runtime）**来驱动这些任务，tokio 就是事实标准。`#[tokio::main]` 做的事是：启动运行时，并在上面运行你的异步 `main`。

先给本章例子配上依赖。在练习项目里执行 `cargo add tokio --features macros,rt-multi-thread`，或直接把下面这段写进 `Cargo.toml`：

```toml
[dependencies]
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
```

`features` 照抄即可：它们分别启用 `#[tokio::main]` 等宏和多线程运行时，具体含义留到后续阶段再深究。

## 10.2 报错一：非 async 上下文里使用 .await

```rust,ignore
async fn health_check() -> u16 {
    200
}

fn main() {
    let status = health_check().await;
    println!("{status}");
}
```

```text
error[E0728]: `await` is only allowed inside `async` functions and blocks
 --> src/main.rs:6:33
  |
5 | fn main() {
  | --------- this is not `async`
  |
6 |     let status = health_check().await;
  |                                 ^^^^^ only allowed inside `async` functions and blocks
```

修复就是 Stage 01 的标准写法：给 `main` 加上 `async`，并用 `#[tokio::main]` 提供运行时：

```rust,ignore
#[tokio::main]
async fn main() {
    let status = health_check().await;
    println!("{status}");
}
```

为什么普通 `fn main` 不行？`.await` 会把当前任务挂起、让运行时去调度别的任务——这件事只有运行在运行时上的异步任务做得到，普通的同步函数没有这个概念。

## 10.3 报错二：忘了 .await

这是初学者最常见的异步错误，也是编译器提示最友好的一个：

```rust,ignore
async fn get_port() -> u16 {
    8000
}

#[tokio::main]
async fn main() {
    let port: u16 = get_port();   // 忘记 .await
    println!("{port}");
}
```

```text
error[E0308]: mismatched types
 --> src/main.rs:7:21
  |
7 |     let port: u16 = get_port();
  |               ---   ^^^^^^^^^^ expected `u16`, found future
  |
note: calling an async function returns a future
help: consider `await`ing on the `Future`
  |
7 |     let port: u16 = get_port().await;
  |                               ++++++
```

`expected u16, found future` 就是那句心智模型的编译器版：**调用 `async fn` 得到的只是 future，`.await` 之后才是值。** 看到 `found future`，第一反应就是检查漏没漏 `.await`。

## 10.4 tokio::spawn：后台任务

`helpers.rs` 里，测试需要在发 HTTP 请求的同时让服务在后台跑着：

```rust,ignore
drop(tokio::spawn(server));
```

`tokio::spawn(future)` 把 future 交给运行时**并发执行**，立即返回一个 `JoinHandle`（句柄，可用来等待任务结束）。类比 Go：

```go
go srv.Serve(ln)   // 不等它结束，主流程继续
```

`drop(...)` 的含义已在第 3 章讲过：显式表示「我有意丢弃句柄、不等待任务」。测试进程退出时运行时被回收，后台服务随之消失，所以测试之间互不留残余进程。

与 Go 的一个直觉差异：tokio 的任务是**协作式**调度的，在 `.await` 点切换；长时间纯计算不放 `.await` 会卡住同线程的其他任务。Stage 08 讲 `spawn_blocking` 时会正面处理这个问题，现在只需有个印象。

## 10.5 #[tokio::test]：给测试同样的运行时

普通单元测试用 `#[test]`；异步测试用 `#[tokio::test]`，它 = `#[test]` + 为这一个用例启动运行时：

```rust,ignore
#[tokio::test]
async fn health_check_works() {
    let app = spawn_app().await;                 // 等测试服务起来
    let response = client.get(url).send().await  // 等响应回来
        .expect("Failed to execute request.");
    assert!(response.status().is_success());
}
```

现在你能读懂测试里每一行 `.await` 的位置逻辑了：`spawn_app()` 是 `async fn`，要 await；`send()` 返回 future，要 await；而 `response.status()` 是普通同步方法，直接调用。

## 10.6 回到 Stage 01

把三个文件连起来读：

- `src/main.rs`：`#[tokio::main]` 启动运行时 → `run(listener)?` 装配出 `Server` → `.await` 运行到结束；
- `src/routes/health_check.rs`：`pub async fn health_check() -> HttpResponse`——actix-web 在每个请求到来时调用它并 `.await` 出响应，函数体里这次没有 `.await`，因为 `HttpResponse::Ok().finish()` 是纯内存构造；
- `tests/api/helpers.rs`：`spawn_app` 里 `tokio::spawn(server)` 起后台服务，测试函数里用 reqwest 发真实请求并 `.await` 响应。

## 动手练习

1. **spawn 与等待练习**：补全下面的骨架，多次运行观察输出顺序，体会「spawn 不等待」；然后把 `drop(handle)` 换成 `handle.await.unwrap()`，再观察顺序变化：

   ```rust,ignore
   #[tokio::main]
   async fn main() {
       let handle = tokio::spawn(async {
           todo!("打印一行后台消息，例如 background task finished")
       });

       println!("main is done");
       drop(handle);
       // 第二步：把上一行换成 handle.await.unwrap(); 再运行几次
   }
   ```
