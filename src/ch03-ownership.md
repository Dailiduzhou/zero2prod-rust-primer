# 所有权与借用

这是 Rust 与 Go 分道扬镳的地方，也是 Stage 01 唯一一道「思考题级」语法点。

Go 有 GC：你只管 `new`，运行时会回收。Rust 没有 GC，它的方案是**所有权（ownership）**：每个值有且只有一个所有者，所有者离开作用域时值被自动释放；围绕它有一整套编译期检查，保证「释放恰好一次，且没有人在释放后还拿着引用」。

本章所有规则可以压缩成三条：

1. 每个值都有**一个**所有者；
2. 把值赋给别的变量、传给函数，所有权默认**移动（move）**，原变量失效；
3. 想临时用一下而不拿走所有权，就**借用（borrow）**：`&T` 只读、`&mut T` 可写，同一时刻**要么任意多个只读，要么恰好一个可写**。

## 3.1 Move：赋值即移交

```rust,ignore
fn main() {
    let s1 = String::from("hello");
    let s2 = s1;
    println!("{s1}, {s2}");
}
```

直觉上这和 Go 的 `s2 := s1` 没区别，但：

```text
error[E0382]: borrow of moved value: `s1`
 --> src/main.rs:4:16
  |
2 |     let s1 = String::from("hello");
  |         -- move occurs because `s1` has type `String`, which does not implement the `Copy` trait
3 |     let s2 = s1;
  |              -- value moved here
4 |     println!("{s1}, {s2}");
  |                ^^ value borrowed here after move
  |
help: consider cloning the value if the performance cost is acceptable
  |
3 |     let s2 = s1.clone();
  |                ++++++++
```

报错把故事讲得完整：`s1` 是 `String`，不实现 `Copy`，所以第 3 行**值移动到了 `s2`**，第 4 行再用 `s1` 就是「使用已移动的值」。

为什么不像 Go 那样让两个变量共享？因为 `String` 内部是一个指向堆内存的指针。若两个变量都持有它、离开作用域时各自释放一次，就是**二次释放（double free）**。Rust 的答案是：同一时刻只允许一个所有者，赋值即移交。

想要两份独立副本，就接受堆分配的成本，照 `help` 说的做：

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1.clone();   // 深拷贝，s1 依然有效
    println!("{s1}, {s2}");
}
```

### Copy 类型：小值的例外

不是所有类型都移动。完全存放在栈上、复制成本极低的类型实现了 `Copy`，赋值时**按位复制**，原变量照常可用：

```rust
fn main() {
    let x = 5;        // i32: Copy
    let y = x;
    println!("{x}, {y}");   // 编译通过：5, 5
}
```

`Copy` 家族包括：所有整数、浮点、`bool`、`char`，以及元素全是 `Copy` 的元组。`String`、`Vec`、文件句柄、网络连接这些**持有资源的类型都不是 `Copy`**。

## 3.2 函数传参同样移动：Stage 01 的思考题

把 Stage 01 的 `spawn_app` 简化成一个脱离框架的模型。`run` 接收 `TcpListener`（一个持有 socket 的资源类型）：

```rust,ignore
use std::net::TcpListener;

fn run(listener: TcpListener) {
    println!("listening on {:?}", listener.local_addr());
}

fn main() {
    let listener = TcpListener::bind("127.0.0.1:0").unwrap();
    run(listener);
    let port = listener.local_addr().unwrap().port();
    println!("port = {port}");
}
```

这正是 Stage 01 思考题让你尝试的「先 `run(listener)`，再读 `port`」：

```text
error[E0382]: borrow of moved value: `listener`
  --> src/main.rs:10:16
   |
 8 |     let listener = TcpListener::bind("127.0.0.1:0").unwrap();
   |         -------- move occurs because `listener` has type `TcpListener`, which does not implement the `Copy` trait
 9 |     run(listener);
   |         -------- value moved here
10 |     let port = listener.local_addr().unwrap().port();
   |                ^^^^^^^^ value borrowed here after move
   |
note: consider changing this parameter type in function `run` to borrow instead if owning the value isn't necessary
```

**函数参数和赋值一样发生移动**：`listener` 的所有权在第 9 行交给了 `run`，`run` 返回后它已经被释放（`run` 的参数离开作用域），第 10 行自然不能再碰。

为什么编译器要在运行前拦截？因为这不是风格问题：如果放行，第 10 行访问的是一个**已被关闭的 socket**，轻则 panic，重则读到被复用的内存。Rust 选择让这类 bug 永远无法通过编译。

**修复方向**取决于语义：这里 `run` 需要拿走监听器去跑服务，所以正确做法是**移动之前先取出端口号**——Stage 01 的 `helpers.rs` 正是这么写的，顺序不是随手排的：

```rust,ignore
let listener = TcpListener::bind("127.0.0.1:0").expect("Failed to bind random port");
// 必须在 listener 的所有权移交给 run 之前先读出实际分配的端口号
let port = listener.local_addr().unwrap().port();
let server = zero2prod::startup::run(listener).expect("Failed to bind address");
```

## 3.3 借用：不拿走所有权的使用方式

如果每个函数调用都要拿走所有权，代码会充满「传进去再返回回来」的噪声。**引用**让你只借不拿：

```rust
fn length(s: &String) -> usize {   // &String：只读借用
    s.len()
}                                  // s 离开作用域，但引用不拥有值，什么也不释放

fn main() {
    let s1 = String::from("hello");
    let n = length(&s1);           // 用 & 显式借出
    println!("{s1} has {n} chars"); // s1 仍然有效
}
```

对照 Go：像传指针 `func length(s *string)`，但 Rust 的引用**永远有效、永远非空**，且受下面的借用规则约束。

### 可变借用与「多读或单写」

借用分两种，规则一句话：**同一时刻，要么有任意多个 `&T`，要么有且仅有一个 `&mut T`。**

```rust,ignore
fn main() {
    let mut s = String::from("hello");
    let r = &s;          // 只读借用
    let m = &mut s;      // 同时又要可变借用
    println!("{r} / {m}");
}
```

```text
error[E0502]: cannot borrow `s` as mutable because it is also borrowed as immutable
 --> src/main.rs:4:13
  |
3 |     let r = &s;
  |             -- immutable borrow occurs here
4 |     let m = &mut s;
  |             ^^^^^^ mutable borrow occurs here
5 |     println!("{r} / {m}");
  |                - immutable borrow later used here
```

这条规则的单线程收益是防止「遍历到一半把集合改了」之类的迭代器失效；多线程收益则是**在编译期消灭数据竞争**——Go 需要 `go test -race` 在运行时碰运气发现的问题，Rust 直接不让编译。

注意报错里的 `immutable borrow later used here`：借用从创建**一直活到最后一次使用**。只要把 `println!` 里对 `r` 的使用挪到 `&mut s` 之前，代码就合法了（编译器按实际使用范围计算借用的生命周期，而非机械地数大括号）。

## 3.4 drop：显式、提前释放

所有者离开作用域时，Rust 自动调用其 `drop` 逻辑释放资源（对应 Go 里靠 GC 或 `defer Close()` 做的事）。也可以主动调用 `drop(x)` 提前结束一个值的生命：

```rust,ignore
drop(tokio::spawn(server));
```

`helpers.rs` 里这行的故事是：`tokio::spawn` 返回一个 `JoinHandle`（后台任务的句柄）。Rust 约定「不使用的值」要显式处理，直接写 `tokio::spawn(server);` 会得到 `unused_must_use` 警告。`drop(handle)` 表示「我**有意**不等待任务结束、让它在后台自由运行」——语义上等价于 Go 测试里的 `go srv.Serve(ln)`，只是 Rust 要求你把「丢弃句柄」这个决定写出来。

## 3.5 回到 Stage 01

`spawn_app` 的每一行现在都能用本章规则解释：

- `TcpListener::bind` 产出一个拥有 socket 的值，绑定到 `listener`；
- `port` 是 `u16`，`Copy` 类型，读它不影响 `listener`；
- `run(listener)` **移动**了监听器，所以读端口必须在此之前；
- `server` 被移动进 `tokio::spawn`，句柄被 `drop` 显式丢弃；
- 整个函数结束后，`TestApp { address }` 被**移动**给调用方作为返回值。

## 动手练习

1. 写出「先 `run(listener)` 再读端口」的错误版本，跑 `cargo build`，把报错里三处标注（`move occurs`、`value moved here`、`value borrowed here after move`）分别对应到代码行，再恢复正确顺序。
2. **可变借用练习**：补全下面的骨架，把传入的字符串转成大写（提示：`s.make_ascii_uppercase()`），在 `main` 里调用前后各打印一次，体会「可变借用结束后，原变量照常可用」：

   ```rust,ignore
   fn shout(s: &mut String) {
       todo!("把 s 转成大写")
   }

   fn main() {
       let mut s = String::from("hello");
       println!("before: {s}");
       shout(&mut s);
       println!("after: {s}");
   }
   ```
