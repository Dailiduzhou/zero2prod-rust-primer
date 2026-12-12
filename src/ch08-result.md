# Result 与错误传播

Stage 01 的二进制入口只有两行，却集中了 Rust 错误处理的全部日常：

```rust,ignore
#[tokio::main]
async fn main() -> Result<(), std::io::Error> {
    let listener = TcpListener::bind("127.0.0.1:8000")?;
    run(listener)?.await
}
```

Go 里你写 `(T, error)` 加 `if err != nil { return err }`；Rust 里对应物是 `Result<T, E>` 加 `?`。

## 8.1 `Result<T, E>`：与 Option 同族的枚举

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

- `Ok(T)`：成功，带着结果值；
- `Err(E)`：失败，带着错误值。

标准库里的例子：`"8000".parse::<u16>()` 返回 `Result<u16, ParseIntError>`；`TcpListener::bind(...)` 返回 `Result<TcpListener, std::io::Error>`。

和 `Option` 一样，它是枚举，所以可以用 `match` / `if let` 处理，也可以 `unwrap` / `expect` 断言成功：

```rust
let port: u16 = "8000".parse().unwrap();       // 失败则 panic
let port: u16 = "8000".parse().expect("port"); // 同上，但 panic 信息带上你的话
```

`unwrap` 和 `expect` 的差别只有 panic 输出。对同一段错误输入 `"not-a-number"`：

```text
# unwrap
thread 'main' panicked at src/main.rs:3:44:
called `Result::unwrap()` on an `Err` value: ParseIntError { kind: InvalidDigit }

# expect("Failed to parse port")
thread 'main' panicked at src/main.rs:5:44:
Failed to parse port: ParseIntError { kind: InvalidDigit }
```

`expect` 把「失败时的现场说明」写进代码，排查时少一次复现。Stage 01 的约定是：测试与启动代码里用 `expect("...")` 并写清语义，如 `.expect("Failed to bind address")`。

## 8.2 `?`：一行的错误传播

不用 `?` 的 `parse_port` 要写成：

```rust
fn parse_port(raw: &str) -> Result<u16, std::num::ParseIntError> {
    match raw.parse() {
        Ok(port) => Ok(port),
        Err(e) => Err(e),   // 原样把错误交还给调用方
    }
}
```

`?` 就是这个 `match` 的**语法糖** ：**是 `Ok(v)` 就取出 `v` 继续执行；是 `Err(e)` 就立刻从当前函数 `return Err(e)`**。

```rust
fn parse_port(raw: &str) -> Result<u16, std::num::ParseIntError> {
    let port: u16 = raw.parse()?;
    Ok(port)
}
```

对照 Go：

```go
port, err := strconv.ParseUint(raw, 10, 16)
if err != nil {
    return 0, err
}
return uint16(port), nil
```

## 8.3 `?` 的两条硬约束（各配一次报错）

### 约束一：只能用在返回 `Result`（或 `Option`）的函数里

```rust,ignore
fn main() {
    let listener = std::net::TcpListener::bind("127.0.0.1:0")?;
    println!("{:?}", listener.local_addr());
}
```

```text
error[E0277]: the `?` operator can only be used in a function that returns `Result` or `Option` (or another type that implements `FromResidual`)
 --> src/main.rs:2:62
  |
1 | fn main() {
  | --------- this function should return `Result` or `Option` to accept `?`
2 |     let listener = std::net::TcpListener::bind("127.0.0.1:0")?;
  |                                                              ^ cannot use the `?` operator in a function that returns `()`
  |
help: consider adding return type
  |
1 ~ fn main() -> Result<(), Box<dyn std::error::Error>> {
```

道理很直白：`?` 的语义是「失败就 return Err」，一个返回 `()` 的函数根本没地方装这个 `Err`。

`main` 是特殊的：它**可以**声明为返回 `Result`，这正是 Stage 01 的写法。进程在 `main` 返回 `Err` 时以非零码退出并打印错误：

```rust
fn main() -> Result<(), std::io::Error> {
    let listener = std::net::TcpListener::bind("127.0.0.1:0")?;
    println!("{:?}", listener.local_addr());
    Ok(())   // 返回 Result 的函数，末尾要给出 Ok 值
}
```

### 约束二：错误类型必须能转换过来

一个函数里可能出现多种错误，`?` 要求它们能转成**函数签名里声明的那一种**（通过 `From` trait 自动转换）：

```rust,ignore
use std::num::ParseIntError;

fn parse_config() -> Result<u16, ParseIntError> {
    let port: u16 = "8000".parse()?;
    let _file = std::fs::File::open("config.toml")?;   // io::Error
    Ok(port)
}

fn main() {
    println!("{:?}", parse_config());
}
```

```text
error[E0277]: `?` couldn't convert the error to `ParseIntError`
 --> src/main.rs:5:51
  |
3 | fn parse_config() -> Result<u16, ParseIntError> {
  |                      -------------------------- expected `ParseIntError` because of this
5 |     let _file = std::fs::File::open("config.toml")?;
  |                 ----------------------------------^ the trait `From<std::io::Error>` is not implemented for `ParseIntError`
  |
  = note: the question mark operation (`?`) implicitly performs a conversion on the error value using the `From` trait
```

`ParseIntError` 不知道怎么从 `std::io::Error` 变过来，转换失败。入门级修复是用**擦除错误类型**的 `Box<dyn std::error::Error>`——任何标准错误都能装进去：

```rust
fn parse_config() -> Result<u16, Box<dyn std::error::Error>> {
    let port: u16 = "8000".parse()?;
    let _file = std::fs::File::open("config.toml")?;
    Ok(port)
}
```

生产级做法是自定义错误枚举并为每种来源实现 `From`（`thiserror` crate 一行派生），那是 Stage 07 的主题。现在记住结论：**`?` 不是复制错误，是转换错误**。

## 8.4 回到 Stage 01

```rust,ignore
async fn main() -> Result<(), std::io::Error> {
    let listener = TcpListener::bind("127.0.0.1:8000")?;
    run(listener)?.await
}
```

逐行翻译：绑定失败 → `main` 返回 `Err(io::Error)`，进程非零退出；`run(listener)?` 同样是 `io::Error`（`run` 的签名就是 `Result<Server, std::io::Error>`），类型一致所以 `?` 直接可用；成功时 `?` 取出 `Server`，`.await` 把它跑到结束——整个表达式就是 `main` 的返回值，所以末尾连 `Ok(())` 都不需要。

测试侧的 `.expect("Failed to execute request.")` 则是另一极：测试里任何意外都值得立刻 panic，让 `cargo test` 红给你看。

## 动手练习

1. 把 PREREQ 自测代码里的 `parse_port` 与 `main` 拼成完整程序，先让 `main` 返回 `()` 并使用 `?`，采集 E0277，再改成返回 `Result` 修复。
2. **`?` 的错误转换练习**：补全下面的骨架（读文件 → `trim()` → `parse()`，两步都用 `?`），然后分别用「文件不存在」和「内容是 abc」触发两种错误，观察打印出的错误链：

   ```rust,ignore
   fn read_port_file(path: &str) -> Result<u16, Box<dyn std::error::Error>> {
       let raw = todo!("用 std::fs::read_to_string 读文件，失败用 ? 传播");
       let port = todo!("把 raw.trim() 解析成 u16，失败用 ? 传播");
       Ok(port)
   }

   fn main() {
       println!("{:?}", read_port_file("port.txt"));
   }
   ```
