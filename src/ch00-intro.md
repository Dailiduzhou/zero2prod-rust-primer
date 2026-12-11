# 导读：把编译器当老师

这是一本**最小、够用的 Rust 语法热身书**，写给已经会用 Go 写 Web 服务、但还没碰过 Rust 的你。

它不是一本完整的语言教材，而是 [zero2prod](https://github.com/LukeMathWalker/zero-to-production) 项目 **Stage 01（最小 Web 服务骨架）** 的伴读材料：Stage 01 里出现的每一个「卡得住 Go 选手」的语法点，都在这里用一个最小例子讲透，再回到工程代码里重读一遍。

## 怎么读这本书

Rust 的学习曲线里，最陡的一段不是语法规则，而是**心态**：在 Go 里，编译器负责检查拼写和类型；在 Rust 里，编译器还会管你的内存使用方式。你会频繁看到红色的报错，这不是你写得差，而是 Rust 把别的语言里「运行到凌晨三点才炸」的问题，提前到了编译期。

所以本书的每个知识点都按同一个节奏展开：

1. **从 Stage 01 的真实代码切入**——这个语法点在工程里长什么样；
2. **最小可运行例子**——脱离框架，用一个 `main.rs` 讲清规则；
3. **故意写错**——贴出**真实采集的编译器报错**（本书所有报错均由 `rustc 1.99.1` 实际编译产生，可复现）；
4. **逐行读报错，然后修复**；
5. **回到 Stage 01 重读那段代码**，最后留一道动手练习。

配套的阶段文档是 `docs/stages/stage-01.md` 与 `docs/PREREQ_RUST.md`，本书负责其中的「语言」部分。

## 五分钟学会读编译器报错

先别管所有权是什么，看这段代码：

```rust,ignore
fn main() {
    let x = 5;
    x = 6;
    println!("{x}");
}
```

`cargo build`，编译器说：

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

一条 Rust 报错永远包含四类信息，值得逐段读：

| 部分 | 例子 | 作用 |
| :--- | :--- | :--- |
| 错误编号与一句话摘要 | `error[E0384]: cannot assign twice to immutable variable` | 编号可以拿去查官方解释：`rustc --explain E0384` |
| 位置与上下文标注 | `--> src/main.rs:3:5` 加上下方的源码与 `^^^^` | 指出出错位置；`-` 标注相关历史（第一次赋值在哪） |
| `help` 建议 | `let mut x = 5` | 编译器经常直接给出**可应用的修复**，`+++` 是要加的内容 |
| 关联 warning | 本例省略 | 警告不阻断编译，但项目 CI 会用 `-D warnings` 把它们升级为错误 |

> **经验法则**：先读摘要，再读 `help`，最后回头读上下文标注。Rust 编译器的建议质量很高，照着改通常就对；但**理解为什么**，要靠本书后面的章节。

## 环境约定

- 本书所有独立例子都可以放进 `cargo new` 生成的 `src/main.rs` 里直接运行，无需第三方依赖（异步一章除外，会注明加 `tokio`）。
- 本书刻意**不讲**：生命周期标注、智能指针、`unsafe`、手写宏、`Future` 底层原理。它们会在 Stage 04 之后自然出现，现在学只会劝退。
- 遇到本书没覆盖的报错，把错误编号喂给 `rustc --explain <编号>`，或者带着编号去查 [Rust 官方错误索引](https://doc.rust-lang.org/error_codes/error-index.html)。

开始吧。下一章先把 Cargo 这个「Go 里的 go.mod + go build + go test 合体」玩熟。
