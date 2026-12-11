# 变量、可变性与表达式

Stage 01 的 `tests/api/helpers.rs` 里有两行很普通的代码：

```rust,ignore
let port = listener.local_addr().unwrap().port();
let server = zero2prod::startup::run(listener).expect("Failed to bind address");
```

「普通」只是表面。`let` 的绑定规则、类型推断、表达式求值方式，都和 Go 有系统性的差异。

## 2.1 变量默认不可变

Go 里 `x := 5` 之后随时可以 `x = 6`。Rust 里，`let` 声明的绑定**默认不可变**：

```rust,ignore
fn main() {
    let x = 5;
    x = 6;
    println!("{x}");
}
```

```text
error[E0384]: cannot assign twice to immutable variable `x`
 --> src/main.rs:3:5
  |
2 |     let x = 5;
  |         - first assignment to `x`
3 |     x = 6;
  |     ^^^^^ cannot assign twice to immutable variable
  |
help: consider making this binding mutable
  |
2 |     let mut x = 5;
  |         +++
```

**修复**：确定要重新赋值，就显式写 `let mut x = 5;`。

注意不可变的是**绑定**（binding），不是值本身。`mut` 允许你把整个值换掉，至于「能不能改值的内部」，那是第 3 章借用规则和第 5 章 `&mut self` 管的事。

> Go 对照：没有直接对应物，接近 `const` 与 `var` 的区别，但 Rust 的不可变是**默认值**，`const` 则是另一回事（编译期常量，必须写类型、必须是大写命名，如 `const MAX_PORT: u16 = 65535;`）。

## 2.2 类型推断与显式标注

```rust
let port = 8000;          // 推断为 i32（整数字面量的默认类型）
let port: u16 = 8000;     // 显式标注为 u16
let port = 8000u16;       // 后缀写法，等价于上一行
```

Rust 有强大的局部类型推断，但**函数签名必须写全类型**。标注错误会被立即拦下：

```rust,ignore
fn main() {
    let port: u16 = "8000";
    println!("{port}");
}
```

```text
error[E0308]: mismatched types
 --> src/main.rs:2:21
  |
2 |     let port: u16 = "8000";
  |               ---   ^^^^^^ expected `u16`, found `&str`
  |               |
  |               expected due to this
```

读这条报错的关键行是 `expected u16, found &str`：左边是你要的，右边是实际给的。`E0308`（类型不匹配）是全书出现频率最高的错误，后面还会以别的形态反复出现。

### 常用标量类型速查

| 类型 | 含义 | Go 对照 |
| :--- | :--- | :--- |
| `u8` / `u16` / `u32` / `u64` | 无符号整数，端口号用 `u16` | `uint16` 等 |
| `i32` / `i64` | 有符号整数，`i32` 是字面量默认类型 | `int32` 等 |
| `usize` | 与指针等宽，用于索引和长度 | `int`（用于 `len` 的场合） |
| `f64` | 双精度浮点，浮点字面量默认类型 | `float64` |
| `bool` | `true` / `false` | `bool` |
| `char` | Unicode 标量值，4 字节 | `rune` |
| `()` | 单元类型，「没有值」 | 无（接近函数无返回值） |

字符串类型（`String` / `&str`）专门留到第 4 章。

## 2.3 表达式 vs 语句：分号决定值

Rust 是**面向表达式**的语言。几乎所有东西都有值，分号会把表达式变成语句、丢掉它的值：

```rust,ignore
fn main() {
    let port: u16 = {
        let raw = 8000;
        raw + 1;      // 注意这个分号
    };
    println!("{port}");
}
```

```text
error[E0308]: mismatched types
 --> src/main.rs:2:21
  |
  |     let port: u16 = {
  |  _____________________^
3 | |         let raw = 8000;
4 | |         raw + 1;
  | |                - help: remove this semicolon to return this value
5 | |     };
  | |_____^ expected `u16`, found `()`
```

编译器连修复方案都给了：**去掉分号**。块 `raw + 1` 的值是整个块的值；加了分号，块就退化为依次执行语句、最终得到单元值 `()`。

这条规则直接解释了函数定义的写法：

```rust
fn add_one(x: u16) -> u16 {
    x + 1          // 无分号：这是返回值
}

// 等价的啰嗦写法，实际代码中很少用 return 结尾
fn add_one_verbose(x: u16) -> u16 {
    return x + 1;  // 有分号：提前返回语句
}
```

`if` 也是表达式，可以当三元运算符用（Go 没有三元运算符，这里反而更简洁）：

```rust
let port = 8000;
let label = if port == 8000 { "default" } else { "custom" };
assert_eq!(label, "default");
```

## 2.4 遮蔽（Shadowing）：同名再绑定

```rust
fn main() {
    let raw = "8000";
    let raw: u16 = raw.parse().unwrap();  // 同名新绑定，类型都变了
    println!("{raw}");                    // 8000
}
```

第二个 `let` 不是赋值，而是**声明了一个恰好同名的新变量**，旧的被「遮蔽」。这在 Go 里会报 `no new variables on left side of :=` 或造成歧义，在 Rust 里却是惯用手法：同一个逻辑实体经过解析、校验不断「变形」，不用发明 `rawStr`、`rawInt` 这类名字。

遮蔽和 `mut` 的区别：遮蔽可以改类型、且新绑定默认仍不可变；`mut` 赋值不能改类型。

## 2.5 回到 Stage 01

重读 `helpers.rs`：

```rust,ignore
let port = listener.local_addr().unwrap().port();
```

现在你能看出：`port` 被推断为 `u16`（由 `.port()` 的返回类型决定）；`let` 不可变，所以后面没有任何地方给它重新赋值；整行是一个以分号结尾的 `let` 语句。

## 动手练习

1. 写一个函数 `fn describe_port(port: u16) -> &'static str`，用 `if` 表达式实现：8000 返回 `"web"`，其余返回 `"other"`。先故意在分支末尾加分号，观察报错再修掉。
2. 用遮蔽把 `"8080"` 解析成 `u16`，再把得到的数字遮蔽成 `String`（提示：`to_string()`），每步打印。
