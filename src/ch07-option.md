# 枚举、match 与 Option

Stage 01 的测试断言里藏着一个新类型：

```rust,ignore
assert_eq!(Some(0), response.content_length());
```

`content_length()` 返回的不是 `u64`，而是 `Option<u64>`。为什么不是 Go 式的「返回 0 表示没有」或者返回 `nil`？因为 Rust 用类型系统**强制你处理「没有」的情况**。这要从枚举说起。

## 7.1 enum：可以是「这一种或那一种」的类型

Go 的 `iota` 枚举只是整数的别名；Rust 的 `enum` 是**代数数据类型**：每个变体可以携带不同的数据。Go 对照——

```go
type Method int

const (
	MethodGet Method = iota
	MethodPost
)

// Go 的枚举无法表达「Other 携带一个字符串」，
// 只能另开一个结构体字段，靠约定维护它们的关系
```

而 Rust 把「是哪一种」和「携带的数据」收进同一个类型：

```rust
enum Method {
    Get,                 // 无数据变体
    Post,
    Other(String),       // 携带数据的变体
}

fn label(m: Method) -> String {
    match m {
        Method::Get => String::from("GET"),
        Method::Post => String::from("POST"),
        Method::Other(raw) => raw,   // 变体里的数据在这里被绑定出来
    }
}
```

## 7.2 match 必须穷尽

`match` 不是 Go 的 `switch`：它是表达式，且**必须覆盖所有可能性**，少一种都编译不过：

```rust,ignore
fn describe(code: u16) -> &'static str {
    match code {
        200 => "OK",
        404 => "Not Found",
    }
}

fn main() {
    println!("{}", describe(200));
}
```

```text
error[E0004]: non-exhaustive patterns: `0_u16..=199_u16`, `201_u16..=403_u16` and `405_u16..=u16::MAX` not covered
 --> src/main.rs:2:11
  |
2 |     match code {
  |           ^^^^ patterns `0_u16..=199_u16`, `201_u16..=403_u16` and `405_u16..=u16::MAX` not covered
  |
help: ensure that all possible cases are being handled by adding a match arm with a wildcard pattern ...
```

修复：加通配臂 `_`（等价 Go 的 `default`，但 Go 不强制）：

```rust
fn describe(code: u16) -> &'static str {
    match code {
        200 => "OK",
        404 => "Not Found",
        _ => "Other",
    }
}
```

穷尽检查的价值在**维护期**：给 `enum` 新增一个变体，所有 `match` 它的地方都会报错，逼你把每个分支重新想一遍。Go 里加一种状态靠 review 和运气。

## 7.3 `Option<T>`：显式的「可能没有」

标准库用 `enum` 定义了全书最重要的两个类型之一：

```rust
enum Option<T> {
    Some(T),
    None,
}
```

`Option<u64>` 就是「要么有一个 `u64`，要么什么都没有」。它替代了 Go 的 `nil` 指针、`-1` 哨兵值、`(T, bool)` 返回组合。

### 实验：Option 不能当值直接用

```rust,ignore
fn content_length() -> Option<u64> {
    Some(0)
}

fn main() {
    let len: u64 = content_length();
    println!("{len}");
}
```

```text
error[E0308]: mismatched types
 --> src/main.rs:6:20
  |
6 |     let len: u64 = content_length();
  |              ---   ^^^^^^^^^^^^^^^^ expected `u64`, found `Option<u64>`
  |
help: consider using `Option::expect` to unwrap the `Option<u64>` value, panicking if the value is an `Option::None`
  |
6 |     let len: u64 = content_length().expect("REASON");
```

类型不匹配本身就是设计意图：**「有值」和「可能有值」是两种类型**，编译器不允许你假装后者是前者。

### 三种打开 Option 的方式

```rust
let len: Option<u64> = Some(0);

// 1. match：完整处理两种情况
match len {
    Some(n) => println!("length = {n}"),
    None => println!("length unknown"),
}

// 2. if let：只关心其中一种时的简写
if let Some(n) = len {
    println!("length = {n}");
}

// 3. unwrap / expect：断言「这里一定有值」，没有就 panic（进程崩溃）
let n = len.expect("content length should be known");
```

第 3 种是把「处理 None」换成了「崩溃」。在**测试代码**里这是合理且常见的（测试本来就该在意外时失败），Stage 01 的测试也大量这么写；在生产代码里则要谨慎，优先用 `match` / `if let` 或下一章的 `?`。

对 `None` 调用 `unwrap()` 的运行时输出长这样：

```text
thread 'main' panicked at src/main.rs:3:24:
called `Option::unwrap()` on a `None` value
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

## 7.4 回到 Stage 01

```rust,ignore
assert_eq!(Some(0), response.content_length());
```

现在这行完全说得通了：`/health_check` 处理器返回空响应体，HTTP 语义上响应头里**存在**一个为 0 的长度，所以期望是 `Some(0)`——「有值，值为 0」。如果写成 `None`，含义就变成「响应没有声明长度」，是另一个断言。`Option` 把这两种状态区分得清清楚楚。

## 动手练习

1. **穷尽匹配练习**：补全下面的骨架，使 `Some(0)` 返回 `"empty"`、`Some(n)` 返回格式化后的长度、`None` 返回 `"unknown"`。先直接编译这个缺了 `None` 臂的版本看 E0004，再补全：

   ```rust,ignore
   fn describe_len(len: Option<u64>) -> String {
       match len {
           Some(0) => String::from("empty"),
           Some(n) => todo!("用 format! 返回长度"),
           // 注意：这里故意缺少 None 臂
       }
   }

   fn main() {
       println!("{}", describe_len(Some(0)));
       println!("{}", describe_len(Some(128)));
       println!("{}", describe_len(None));
   }
   ```
2. 用 `if let` 改写 `describe_len` 中 `Some(0)` 之外的分支，对比两种写法的可读性。
