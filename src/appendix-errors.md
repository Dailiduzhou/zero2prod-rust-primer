# 附录 A：编译器报错速查表

本书所有报错均使用 `rustc 1.99.1` 实际编译采集。遇到下表之外的报错，用 `rustc --explain <编号>` 查官方解释。

| 编号 | 一句话含义 | 典型诱因 | 本书位置 |
| :--- | :--- | :--- | :--- |
| E0004 | `match` 分支不穷尽 | 漏了 `_` 通配臂或某个 `Option`/`enum` 变体 | [第 7 章](ch07-option.md) |
| E0308 | 类型不匹配 | 标注与实值不符；`Option<T>` 当 `T` 用；块尾多分号；`async fn` 漏 `.await` | [第 2](ch02-variables.md)、[4](ch04-strings.md)、[7](ch07-option.md)、[10](ch10-async.md) 章 |
| E0369 | 二元运算符不适用于该类型 | `assert_eq!` / `==` 的类型没实现 `PartialEq` | [第 9 章](ch09-closures-traits.md) |
| E0382 | 使用已移动的值 | 赋值/传参/闭包捕获后继续使用原变量；`String` 拼接消耗左操作数 | [第 3](ch03-ownership.md)、[4](ch04-strings.md)、[9](ch09-closures-traits.md) 章 |
| E0384 | 给不可变变量二次赋值 | `let` 后重新赋值，忘了 `let mut` | [第 2 章](ch02-variables.md) |
| E0432 | 无法解析的 import | 模块没声明 `mod`；路径写错；试图 import 二进制目标 | [第 1](ch01-cargo.md)、[6](ch06-modules.md) 章 |
| E0502 | 同时存在可变借用与只读借用 | `&s` 还活着时又创建 `&mut s` | [第 3 章](ch03-ownership.md) |
| E0594 | 试图修改 `&` 引用背后的数据 | 在 `&self` 方法里给字段赋值 | [第 5 章](ch05-structs.md) |
| E0603 | 模块/项是私有的 | 路径上某一环缺 `pub` | [第 6 章](ch06-modules.md) |
| E0616 | 结构体字段是私有的 | 跨模块直接访问未标 `pub` 的字段 | [第 5 章](ch05-structs.md) |
| E0728 | 在非 async 上下文使用 `.await` | 普通 `fn main` 或同步函数里 `.await` | [第 10 章](ch10-async.md) |
| E0277 | 某 trait 约束未满足（家族） | `?` 用在返回 `()` 的函数；`?` 的错误类型无法转换；缺 `Debug` | [第 8](ch08-result.md)、[9](ch09-closures-traits.md) 章 |
| （rustdoc） | `broken_intra_doc_links` | 文档链接 `` [`路径`] `` 指向不存在的项；CI 中 `-D warnings` 升级为错误 | [第 11 章](ch11-testing-docs.md) |

## 运行时 panic 速查

| 输出 | 含义 | 本书位置 |
| :--- | :--- | :--- |
| `called Option::unwrap() on a None value` | 对 `None` 调了 `unwrap` | [第 7 章](ch07-option.md) |
| `called Result::unwrap() on an Err value: ...` | 对 `Err` 调了 `unwrap` | [第 8 章](ch08-result.md) |
| `你的信息: 错误内容` | `expect("你的信息")` 触发的 panic | [第 8 章](ch08-result.md) |

任何 panic 都可以用 `RUST_BACKTRACE=1 cargo run` 打印完整调用栈。

## 报错阅读口诀

1. 先看**编号和摘要**，知道是哪一类问题；
2. 再看 `expected ... found ...` 或 `help`，多数时候修复方案已写在其中；
3. 最后读**上下文标注**（`--` / `^^^^` / `note`），弄清「为什么」——这一步才是长进的地方；
4. 同一个根本原因常引发连锁报错，**从上往下修**，修完第一个就重新编译。
