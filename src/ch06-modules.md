# 模块与可见性

Stage 01 的路由组织只用了五行代码，却把 Rust 模块系统的核心机制都用到了：

```rust,ignore
// src/routes/mod.rs
mod health_check;

pub use health_check::*;
```

Go 对照：目录即包、首字母大写导出。Rust 的对照是：**文件即模块、一切默认私有、`pub` 显式导出**。本章把这三件事讲清楚。

## 6.1 mod：文件即模块

```text
src/
├── lib.rs              # crate 根：pub mod routes; pub mod startup;
├── startup.rs          # 对应 lib.rs 里的 mod startup;
└── routes/
    ├── mod.rs          # 对应 lib.rs 里的 mod routes;
    └── health_check.rs # 对应 routes/mod.rs 里的 mod health_check;
```

- `mod health_check;` 不是注释也不是 include，而是**声明**：编译器会去同目录找 `health_check.rs`（或 `health_check/mod.rs`）并把它编译为子模块。漏写 `mod`，文件就只是一段没人编译的文本。
- 模块构成一棵树，根是 `lib.rs`（库）或 `main.rs`（二进制）。`crate::` 指代这棵树的根。

## 6.2 一切默认私有

私有意味着「**只在当前模块及其子模块内可见**」。看最小实验：

```rust,ignore
mod routes {
    mod health_check {
        pub fn health_check() {}
    }
}

fn main() {
    routes::health_check::health_check();
}
```

函数标了 `pub`，模块没标，照样被拦：

```text
error[E0603]: module `health_check` is private
 --> src/main.rs:8:13
  |
8 |     routes::health_check::health_check();
  |             ^^^^^^^^^^^^ private module
  |
note: the module `health_check` is defined here
 --> src/main.rs:2:5
```

**可见性是逐层检查的**：要访问 `routes::health_check::health_check()`，路径上的**每一环**（`routes`、`health_check` 模块、函数本身）都必须对调用方可见。只给函数加 `pub`，就像把门打开却锁着楼门。

修复：`mod routes { pub mod health_check { ... } }`。

## 6.3 use 与 pub use：引入路径 vs 重导出

`use` 把一条长路径引入当前作用域，省去重复书写：

```rust,ignore
use std::net::TcpListener;   // 之后直接写 TcpListener，不用 std::net::TcpListener
use crate::routes::health_check;  // crate:: 从 crate 根开始寻址
```

路径写错会得到 `E0432`：

```rust,ignore
use crate::startup::run;   // 但根本没有声明 mod startup;

fn main() {
    run();
}
```

```text
error[E0432]: unresolved import `crate::startup`
 --> src/main.rs:1:12
  |
1 | use crate::startup::run;
  |            ^^^^^^^ could not find `startup` in the crate root
```

**`pub use` 则是另一件事：重导出（re-export）**。它把别人的东西变成「自己也有」，让外部可以用更短的路径访问。Stage 01 的 `src/routes/mod.rs` 就是典型用法：

```rust,ignore
mod health_check;        // 模块本身保持私有（对外而言）

pub use health_check::*; // 但把模块里的公共内容整体提到 routes 这一层
```

效果是：

```rust,ignore
// startup.rs 里两种写法的对比
use crate::routes::health_check::health_check;  // 如果没有 pub use，就必须穿透到私有模块——E0603
use crate::routes::health_check;                // 有了 pub use，直接从 routes 拿到函数
```

对照 Go：类似于在 `internal/routes/routes.go` 里用 `var HealthCheck = healthcheck.Handler` 把子包的东西提到包级，只是 Rust 用通配 `*` 一次提完。对外隐藏内部文件划分、给调用方一个干净的入口，是 `pub use` 的主要用途。

## 6.4 一张表收尾

| 写法 | 作用 | 不加会怎样 |
| :--- | :--- | :--- |
| `mod foo;` | 声明并编译子模块 | `foo.rs` 不参与编译，路径不存在 |
| `pub mod foo;` | 声明 + 对外可见 | 外部访问报 E0603 |
| `pub fn` / `pub struct` / `pub 字段` | 项本身对外可见 | 外部访问报 E0603 / E0616 |
| `use a::b::c;` | 引入路径，仅当前模块受益 | 每次写全路径 |
| `pub use a::b::c;` | 引入 + 重导出 | 外部无法经本模块访问 `c` |
| `crate::...` | 从 crate 根开始的绝对路径 | — |

## 6.5 回到 Stage 01

顺着调用链走一遍：`lib.rs` 用 `pub mod routes;` 暴露路由层 → `routes/mod.rs` 用私有 `mod health_check;` 编译文件、用 `pub use health_check::*;` 把函数提到路由层 → `startup.rs` 用 `use crate::routes::health_check;` 一行导入 → 注册进 `App`。测试二进制则通过 `use crate::helpers::spawn_app;`（`tests/api/main.rs` 里 `mod helpers;`）复用辅助函数——**测试 crate 也有自己的模块树**，规则一模一样。

## 动手练习

1. 在 Stage 01 练习分支上完成 `GET /ping` 练习时，故意先只写 `mod ping;` 不写 `pub use ping::*;`，在 `startup.rs` 里 `use crate::routes::ping;`，观察报错，再补上重导出。
2. 把 `pub use health_check::*;` 改成 `pub use health_check::health_check;`（具名重导出），跑通构建，说说两种写法在「以后给文件里加新函数」时的差别。
