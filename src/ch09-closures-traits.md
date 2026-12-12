# 闭包与 Trait 直觉

Stage 01 的装配核心是一行链式调用：

```rust,ignore
let server = HttpServer::new(|| App::new().route("/health_check", web::get().to(health_check)))
    .listen(listener)?
    .run();
```

两个新东西：`|| ...` 闭包，以及 `web::get().to(health_check)` 背后「函数也能当值传」的 trait 机制。本章给这两样一个够用版理解，顺带解决 `#[derive(...)]` 的疑问。

## 9.1 闭包：能捕获环境的匿名函数

Go 里你早写过匿名函数：

```go
http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) { ... })
```

Rust 闭包写作 `|参数| 表达式`，无参数时就是 `||`：

```rust
fn main() {
    let port = 8000;

    // 无参闭包，捕获了外部的 port
    let describe = || {
        println!("serving on {port}");
    };
    describe();   // 像函数一样调用
    describe();   // 可以反复调用
}
```

闭包与普通函数的区别就在**捕获**：它能直接使用定义处作用域里的变量，无需作为参数传入。编译器会自动推断捕获方式（只读借用、可变借用或移动），需要强制移动时写 `move`：

### 实验：move 闭包拿走所有权之后

```rust,ignore
fn main() {
    let address = String::from("http://127.0.0.1:8000");
    let worker = move || {
        println!("serving {address}");
    };
    worker();
    println!("address = {address}");
}
```

```text
error[E0382]: borrow of moved value: `address`
 --> src/main.rs:7:26
  |
2 |     let address = String::from("http://127.0.0.1:8000");
  |         ------- move occurs because `address` has type `String`, which does not implement the `Copy` trait
3 |     let worker = move || {
  |                  ------- value moved into closure here
  | ...
7 |     println!("address = {address}");
  |                          ^^^^^^^ value borrowed here after move
  |
help: consider cloning the value before moving it into the closure
```

`move` 把 `address` 的所有权移进了闭包——闭包本身也是一个值，拥有自己的环境。这仍属第 3 章规则，只是这次移动发生在「值进入闭包」这一步。修复照旧：要么 `clone` 出一份移进去，要么去掉 `move` 改为借用（只要闭包不比原变量活得久）。

## 9.2 为什么 HttpServer::new 要一个闭包，而不是一个 App

Stage 01 的思考题：为什么不能像 Gin 那样 `r := gin.Default()` 建一个全局路由对象传进去？

因为 actix-web 会启动**多个工作线程**，每个线程需要一份**独立的 `App` 实例**。如果传入一个建好的 `App`，要么所有线程共享它（那每个字段都得是可跨线程共享的，所有权和可变借用规则会逼迫大量锁），要么把它移动到某一个线程（其余线程没得用）。

框架的选择是：**传入一个「能反复造出 App」的工厂**。闭包 `|| App::new().route(...)` 就是这个工厂——每个工作线程调用一次，各拿各的实例：

```rust,ignore
// 概念模型：框架内部大致在做这样的事（简化伪代码）
for _worker in 0..thread_count {
    let app = factory();   // 每个线程调用闭包，得到自己的 App
    // 在这个线程里用 app 处理请求
}
```

Go 的 Gin 用「对象内部全程加锁/无状态」来规避这个问题；Rust 倾向于用类型系统把「共享」与「独立」分开。读 Stage 01 的代码时，把 `HttpServer::new(|| ...)` 直接理解为「**每个工作线程执行一次这个闭包**」就够了。

## 9.3 Trait：显式实现的接口

Go 的 interface 是隐式满足：类型有这些方法就自动是接口。Rust 的 trait 必须**显式声明实现**：

```rust
trait Describable {
    fn describe(&self) -> String;
}

struct TestApp {
    address: String,
}

impl Describable for TestApp {
    fn describe(&self) -> String {
        format!("TestApp at {}", self.address)
    }
}

fn main() {
    let app = TestApp { address: String::from("http://127.0.0.1:8000") };
    println!("{}", app.describe());
}
```

你现在不需要会设计 trait，但需要能看懂「某类型没有实现某 trait」这一类报错——它们是工程里最常见的报错之一。

## 9.4 derive：让编译器替你 impl

最常用的 trait（`Debug` 打印、`Clone` 克隆、`PartialEq` 相等比较）有一个快捷方式：**派生宏** `#[derive(...)]`，让编译器按字段自动生成实现。

### 实验一：没有 Debug 就不能 `{:?}`

```rust,ignore
struct TestApp {
    address: String,
}

fn main() {
    let app = TestApp { address: String::from("http://127.0.0.1:8000") };
    println!("{:?}", app);
}
```

```text
error[E0277]: `TestApp` doesn't implement `Debug`
 --> src/main.rs:7:22
  |
7 |     println!("{:?}", app);
  |               ----   ^^^ `TestApp` cannot be formatted using `{:?}` because it doesn't implement `Debug`
  |
help: consider annotating `TestApp` with `#[derive(Debug)]`
  |
1 + #[derive(Debug)]
2 | struct TestApp {
```

### 实验二：assert_eq! 需要 PartialEq

```rust,ignore
#[derive(Debug)]
struct TestApp {
    address: String,
}

fn main() {
    let a = TestApp { address: String::from("a") };
    let b = TestApp { address: String::from("a") };
    assert_eq!(a, b);
}
```

```text
error[E0369]: binary operation `==` cannot be applied to type `TestApp`
  --> src/main.rs:9:5
   |
 9 |     assert_eq!(a, b);
   |     ^^^^^^^^^^^^^^^^
   |
note: an implementation of `PartialEq` might be missing for `TestApp`
help: consider annotating `TestApp` with `#[derive(PartialEq)]`
```

两次修复合并起来，就是工程里最常见的结构体头：

```rust
#[derive(Debug, PartialEq)]
struct TestApp {
    address: String,
}
```

`Clone` 同理：加上 `#[derive(Clone)]` 后才有 `.clone()` 方法可用（第 3 章的修复建议得以成立）。`derive` 要求**所有字段**都实现了对应 trait；标准库类型基本都实现了，所以普通结构体加 derive 总是一帆风顺。

顺带认识测试里两个断言宏（下一章细讲测试）：

- `assert!(cond)`：条件为假则 panic；
- `assert_eq!(left, right)`：左右不等则 panic，并用 `Debug` 打印双方——这就是它同时需要 `PartialEq + Debug` 的原因。

## 9.5 回到 Stage 01

- `|| App::new()...`：无参闭包、工厂模式、每线程一份 `App`；
- `web::get().to(health_check)`：把**函数项** `health_check` 作为值传给 `to`，由框架内部的 trait 约束保证「它是个合法的异步处理器」——现在只需知道函数也能当值；
- 测试里的 `assert_eq!(Some(0), response.content_length())`：比较的是 `Option<u64>`，标准库类型，`PartialEq + Debug` 早就实现好了，所以无需任何 derive。

## 动手练习

1. **函数与闭包同参练习**：补全下面的骨架，分别传一个普通函数和一个捕获了局部变量的闭包给 `run_twice`（`impl Fn()` 表示「接受任何实现了无参调用 trait 的值」），观察输出：

   ```rust,ignore
   fn run_twice(f: impl Fn()) {
       f();
       f();
   }

   fn plain() {
       println!("called from a plain function");
   }

   fn main() {
       run_twice(plain);

       let name = String::from("muxi");
       let closure = todo!("定义一个打印 name 的闭包");
       run_twice(closure);
   }
   ```
2. 给一个结构体依次做三个实验：不加 derive 直接 `{:?}` 打印；只加 `Debug` 后 `assert_eq!`；补全 `Debug + PartialEq` 后跑通。把三条报错各读一遍，注意 `help` 的措辞差异。
