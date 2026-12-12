# 字符串：String 与 &str

Go 只有一个 `string`，不可变、传值时复制头部。Rust 把字符串拆成两种常用类型：

| 类型 | 是什么 | 拥有数据吗 | Go 里最近的直觉 |
| :--- | :--- | :--- | :--- |
| `String` | 堆上的、可增长的 UTF-8 字节串 | **拥有** | 自己 `make` 出来、要负责生命周期的 `[]byte` |
| `&str` | 对一段 UTF-8 字节的**只读借用视图**（切片） | 不拥有，指向别人的数据 | 指向某段内存的 `string` 只读引用 |

字符串字面量 `"hello"` 的类型是 `&'static str`：它硬编码在二进制里，程序全程有效，天然是个只读视图。

## 4.1 两种类型的互转

```rust,ignore
fn main() {
    let s: String = "hello";
    println!("{s}");
}
```

```text
error[E0308]: mismatched types
 --> src/main.rs:2:21
  |
2 |     let s: String = "hello";
  |            ------   ^^^^^^^ expected `String`, found `&str`
  |
help: try using a conversion method
  |
2 |     let s: String = "hello".to_string();
  |                            ++++++++++++
```

字面量是 `&str`，不能直接当 `String` 用。照 `help` 修复，记住三个常用转换：

```rust
let owned: String = "hello".to_string();   // &str -> String，分配堆内存
let owned2 = String::from("hello");        // 等价的另一种写法

let view: &str = &owned;                   // &String -> &str，自动发生（deref 转换）
let view2: &str = owned.as_str();          // 等价的显式写法
```

## 4.2 为什么函数参数优先用 `&str`

同一个「打招呼」功能，三种参数签名带来三种调用体验：

```rust
fn greet_owned(name: String) { println!("hello, {name}"); }  // 拿走所有权
fn greet_ref(name: &String) { println!("hello, {name}"); }   // 只接受 String 的引用
fn greet_str(name: &str) { println!("hello, {name}"); }      // 最通用

fn main() {
    let owned = String::from("muxi");

    greet_ref(&owned);     // &String：只能传 String 的引用
    greet_str(&owned);     // &str：&String 自动转换（deref 转换）
    greet_str("rust");     // &str：字面量本身就是 &str，直接传
    // greet_ref("rust");  // 取消注释报 E0308：字面量不是 &String

    greet_owned(owned);    // String：所有权被移动进函数
    // println!("{owned}"); // 取消注释报 E0382：owned 已被移动
}
```

对照可见：`String` 参数逼调用方交出所有权（或克隆），`&String` 参数把字面量挡在门外，只有 `&str` 两种来源都接受。

Stage 01 的测试里有这样的调用：

```rust,ignore
client.get(format!("{}/health_check", app.address))
```

`app.address` 是 `String`，`format!` 产出 `String`，而 `reqwest` 的 `get` 接受的是「能变成 URL 的东西」。在**你自己写的函数**里，惯用原则是：**只读参数一律声明为 `&str`，不要声明为 `&String` 或 `String`**。

```rust
fn greet(name: &str) {
    println!("hello, {name}");
}

fn main() {
    let owned = String::from("muxi");
    greet(&owned);     // String 借用进来：&String 自动转成 &str
    greet("rust");     // 字面量本身就是 &str
}
```

`&str` 参数同时接受两种来源，是最通用的签名；声明成 `String` 则每次调用都要交出所有权或克隆，声明成 `&String` 则把字面量挡在门外。

## 4.3 拼接与 format!

`+` 运算符在 `String` 上的签名很特殊：左边被**移动**，右边必须是 `&str`。

```rust,ignore
fn main() {
    let s1 = String::from("hello, ");
    let s2 = String::from("world");
    let s3 = s1 + &s2;
    println!("{s1} / {s3}");
}
```

```text
error[E0382]: borrow of moved value: `s1`
 --> src/main.rs:5:16
  |
2 |     let s1 = String::from("hello, ");
  |         -- move occurs because `s1` has type `String`, which does not implement the `Copy` trait
4 |     let s3 = s1 + &s2;
  |              -- value moved here
5 |     println!("{s1} / {s3}");
  |                ^^ value borrowed here after move
```

`+` 的实现会**复用 `s1` 的堆缓冲区**，把 `s2` 的内容追加进去再返回——为了零额外分配，代价是 `s1` 被消耗。这是所有权规则的又一次现身，而不是字符串特有的怪癖。

实际工程里更常用 `format!` 宏，它**只借用不移动**，可读性也更好。

传参规则要记清：**无论传入的是 `String`、`&str` 还是数字，`format!` 都只会借用它们**——宏在展开时自动对每个实参取引用（相当于手动写 `&address`），用 `{}` 占位符调用其 `Display` 实现完成格式化。因此 `String` 实参不会被移动，格式化完成后原变量照常可用；而 `format!` 自身返回的是一个全新的、由你拥有的 `String`：

```rust
let port = 54321;
let address: String = format!("http://127.0.0.1:{port}");   // 花括号内可直接写变量名（内插）
let url: String = format!("{}/health_check", address);       // 也可以按位置传入表达式
println!("{url}");                                   // address 依然可用
```

`format!` 返回崭新的 `String`。`println!` / `panic!` / `assert!` 系列宏使用完全相同的格式化语法。

## 4.4 回到 Stage 01

`helpers.rs` 的收尾：

```rust,ignore
TestApp {
    address: format!("http://127.0.0.1:{port}"),
}
```

- `port` 是 `u16`，`format!` 借用并格式化它，得到 `String`；
- 这个 `String` 被移进 `TestApp` 结构体，`TestApp` 再被移动给测试函数；
- 测试里 `format!("{}/health_check", app.address)` 只**借用** `app.address`，所以同一个 `app` 可以连续发多个请求。

## 动手练习

1. 写 `fn base_url(host: &str, port: u16) -> String`，用 `format!` 拼出 `http://host:port`，分别用字面量和 `String` 变量调用它。
2. 把上题改用 `+` 拼接实现一遍，观察谁被移动、哪里需要 `&`，再体会为什么工程里更常见 `format!`。
