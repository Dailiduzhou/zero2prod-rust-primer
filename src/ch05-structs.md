# 结构体与 impl

Stage 01 的 `TestApp` 是全书第一个结构体：

```rust
pub struct TestApp {
    pub address: String,
}
```

Go 对照很直接：`type TestApp struct { Address string }`。差异在于**字段默认私有**（`pub` 才导出，不是首字母大写），以及方法写在独立的 `impl` 块里。

## 5.1 定义、初始化与字段简写

```rust
struct TestApp {
    address: String,
}

fn main() {
    let address = String::from("http://127.0.0.1:8000");

    let app1 = TestApp { address: String::from("http://127.0.0.1:8001") };
    let app2 = TestApp { address };          // 字段与变量同名时可简写
    // 注意：address 已被移动进 app2，下面再用会报 E0382

    println!("{}", app1.address);
    println!("{}", app2.address);
}
```

要点：

- 初始化用**字面量语法** `TestApp { address: ... }`，每个字段都必须给值（没有 Go 的零值省略）；
- `TestApp { address }` 是 `TestApp { address: address }` 的简写；
- 字段是 `String`，初始化即发生所有权移动——第 3 章的规则在这里原样适用。

## 5.2 impl 块与三种 self

方法不写在结构体里，而是写在 `impl` 块中。`PREREQ_RUST.md` 自测代码里的 `Config` 是标准形态：

```rust
struct Config {
    host: String,
    port: u16,
}

impl Config {
    // 关联函数（无 self）：Go 里没有对应物，接近包级构造函数 NewConfig
    fn new(host: &str, port: u16) -> Config {
        Config { host: host.to_string(), port }
    }

    // 方法：&self 只读借用接收者
    fn address(&self) -> String {
        format!("{}:{}", self.host, self.port)
    }
}

fn main() {
    let cfg = Config::new("127.0.0.1", 8000);   // 关联函数用 :: 调用
    println!("Listening on {}", cfg.address()); // 方法用 . 调用
}
```

接收者有三种形态，正好对应第 3 章的三种使用方式：

| 写法 | 含义 | Go 对照 |
| :--- | :--- | :--- |
| `&self` | 只读借用，方法结束后还能用 | `func (c *Config)` 且不改字段 |
| `&mut self` | 可变借用，可以改字段 | `func (c *Config)` 改字段 |
| `self` | **拿走所有权**，方法结束后调用方不能再用 | 无（值接收者其实是拷贝，语义不同） |

### 实验：在 `&self` 方法里改字段

```rust,ignore
struct Counter {
    n: u32,
}

impl Counter {
    fn bump(&self) {
        self.n += 1;
    }
}

fn main() {
    let c = Counter { n: 0 };
    c.bump();
}
```

```text
error[E0594]: cannot assign to `self.n`, which is behind a `&` reference
 --> src/main.rs:7:9
  |
7 |         self.n += 1;
  |         ^^^^^^^^^^^ `self` is a `&` reference, so it cannot be written to
  |
help: consider changing this to be a mutable reference
  |
6 |     fn bump(&mut self) {
  |              +++
```

修复分两步，缺一不可：

```rust
struct Counter {
    n: u32,
}

impl Counter {
    fn bump(&mut self) {       // 1. 接收者改为 &mut self
        self.n += 1;
    }
}

fn main() {
    let mut c = Counter { n: 0 };  // 2. 调用方的绑定也必须是 mut
    c.bump();
}
```

第 2 步呼应第 2 章：能否产生可变借用，取决于绑定本身是不是 `mut`。Rust 把「这个值会被修改」从类型签名一路标注到变量声明。

## 5.3 字段可见性

结构体写成 `pub struct` 只表示**类型**可见，字段仍然默认私有：

```rust,ignore
mod app {
    pub struct TestApp {
        address: String,
    }
}

fn main() {
    let app = app::TestApp { address: String::from("http://127.0.0.1:8000") };
    println!("{}", app.address);
}
```

```text
error[E0616]: field `address` of struct `TestApp` is private
 --> src/main.rs:9:24
  |
9 |     println!("{}", app.address);
  |                        ^^^^^^^ private field
```

修复方式有两种，按场景选：

1. 字段就是给外部读写的 → 加 `pub`（Stage 01 的 `TestApp.address` 就是 `pub`，所以测试函数能直接 `app.address`）；
2. 字段需要保护 → 保持私有，提供 `pub fn address(&self) -> &str` 访问器。

模块与 `pub` 的完整体系是下一章的主题。

## 5.4 回到 Stage 01

- `TestApp` 的 `address` 是 `pub`：测试代码与 `helpers` 是不同模块，需要跨模块读字段；
- `spawn_app() -> TestApp` 是关联函数式的构造：直接返回字面量初始化的结构体；
- `Config::address(&self)`（PREREQ 自测代码）展示了最典型的只读方法：内部 `format!` 只借用 `self.host`，方法结束后 `cfg` 照常可用。

## 动手练习

1. **消耗所有权的链式配置**：补全下面的骨架，给 `Config` 增加 `with_port(self, port: u16) -> Config`（消耗原值、改端口、返回新值）。补全后先预测最后那行 `println!` 的报错，再编译验证：

   ```rust,ignore
   struct Config {
       host: String,
       port: u16,
   }

   impl Config {
       fn with_port(self, port: u16) -> Config {
           todo!("修改 self.port 并返回 self")
       }
   }

   fn main() {
       let cfg = Config { host: String::from("127.0.0.1"), port: 8000 };
       let cfg2 = cfg.with_port(9000);
       println!("{}", cfg2.port);
       println!("{}", cfg.port);   // 这行会发生什么？
   }
   ```
2. 把 `TestApp` 的 `address` 改回私有，补一个 `pub fn address(&self) -> &str` 访问器，并修改测试中的调用点。想想为什么这里返回 `&str` 而不是 `String`。
