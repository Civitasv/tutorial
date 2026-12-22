# Rattle 调研报告：面向 AI 时代的可验证系统编程语言

> **副标题**：从基本语法、核心设计、准确性原理，到设计灵感、历史谱系、局限与视频讲解建议
>
> **调研对象**：Anthropic 开源项目 [`anthropics/rattle`](https://github.com/anthropics/rattle)（`main` 分支快照，2026-12-17 获取；Apache-2.0；Research preview）
>
> **报告日期**：2026-12-21　**作者**：Antt（在 Orca 中运行）
>
> **证据标注约定**：〔仓库〕= 仓库文档/源码明确写出的事实或主张；〔公开〕= 公开媒体报道（技术事实仍以仓库为准）；〔实测〕= 本机 Docker 环境的实际执行记录；〔实测-macOS〕= 本机 Apple Silicon macOS 上社区移植版 `punnerud/rattle-macos` 的实际执行记录（见附录 B.5）；〔分析〕= 本报告作者的理解、比较或判断。仓库本身声明 Rattle/AnTT 是 **research preview、不维护、不接受贡献、未做安全审计、不得用于生产**，因此所有"官方声称"都应视为作者自述，而非独立审计结论。

---

## 摘要（一页看懂）

**Rattle 是什么？** 一句话：**一门长得像 Rust、默认带线性类型与所有权/借用、用契约（`requires` / `ensures`）描述行为、用依赖类型证明助手 AnTT 检查证明、并有"从 MIR 到 x86-64 Linux 可执行文件"语义保持证明的系统编程语言**。它不是 Rust 的替代品或分支，而是一门新的实验性语言；它把 Rust 当"语法与类型系统的底座"，把 Iris/RustBelt 系的程序逻辑当"证明方法"，把 AnTT 当"证明检查器"，把自研 x86/Linux 形式模型当"机器语义的落点"〔仓库〕。

**三个组成部分（"三件套"）**〔仓库〕：

| 组件 | 作用 |
|---|---|
| `rattle/` | Rattle 语言本体、自举编译器、程序逻辑、标准库、示例 |
| `antt/` | AnTT：预可预测（predicative）Cartesian cubical 依赖类型论与证明助手，契约和证明都用它写 |
| `x86-model/` | x86-64 处理器与 Linux 用户态进程的形式模型（Lean 与 AnTT 双实现），且 Lean 版可执行，能启动 Linux、运行 GCC/Python/Java/nginx/Doom/Lean 等真实程序 |

**官方三大目标**〔仓库 `README.md`〕：

1. **Correctness（正确性）**：对通用程序做端到端验证，一直覆盖到可执行文件字节在目标处理器上的运行；默认内存安全，并可扩展到大型系统的功能正确性证明，同时明确列出环境假设。
2. **Fast compilation（快速编译）**：目标是 debug 构建比 Rust 快 10 倍、增量模式从编辑到二进制 < 100ms。
3. **Fast binaries（高性能二进制）**：表达力与 Rust 相当，适用于 OS 内核、驱动、语言运行时、分布式系统等底层场景；拥有"完全验证、自托管"的 O3 后端，目标是与 LLVM O3 竞争。

**它真正新的地方（本报告的核心判断）**〔分析〕：

- **不是"第一门可验证语言"**：Hoare 逻辑（1969）、契约式设计（Eiffel）、依赖类型（Coq/Agda/Lean）、细化类型（Liquid Haskell）、可编译验证语言（F*/Low*、ATS）、Rust 验证工具（Verus/Creusot/Prusti/Kani）、端到端验证编译器/内核（CompCert、CakeML、seL4、CertiKOS、Bedrock2）都有几十年积累。
- **新在组合与工程完成度**：把"Rust 式通用系统语言 + 依赖类型证明助手 + RustBelt 系程序逻辑 + 有形式语义的 MIR + 到机器码的验证后端 + 可执行的 x86/Linux 模型 + 自举 + 面向 AI agent 的设计"放在一个开源仓库里，此前没有公开系统做到同样组合。
- **"提高准确性"的机制是可靠的工程链条，而非魔法**：把运行时检查/潜在 UB 改成 **编译期全称量化的证明义务**；证明由**小内核逐项重查**；契约按函数组合；后端证明保持语义；公理、漏洞和可信基都显式列出。但它**仍然是"条件性正确"**：规格可能写错/写弱，前端未证明，模型匹配是测试而非证明，FFI 公理、资源耗尽、时序/侧信道等不在保证内。
- **成熟度仍是早期研究原型**：自举需 4–6 小时（12 核/32 GiB），全量测试约 90+45 分钟，文档明确列出大量已知 bug、漏洞与未支持项。**适合研究、教学、高保障原型与 AI 辅助证明研究；不适合生产、长期维护、多平台/生态依赖或安全认证。**

**本机实测状态（截至 2026-12-22 02:32）**：我们在 Windows 11 + Docker Desktop 中搭建了 `rattle-env` 镜像与 `rattle-dev` 容器，使用命名卷持久化源码与 Bazel 缓存。自举曾因宿主机睡眠中断 11 小时，又因容器重建丢失 musl target 在 Stage 2 失败一次；修复后于 **2026-12-22 00:44 成功完成**（`EXIT 0`，Stage 4/5 逐字节一致，`build/rattle` 107 MB）。README 冒烟 `cat`（输出 `hello`）与 `stack_test`（PASSED）通过；`bazel test //compiler:proved //compiler:verdicts` 307 tests pass；`bazel test --define checked=off //...` 首轮 4091/4092 通过，唯一 `//tests/runner:check_test` 在并行负载下信号测试超时、单独重跑 14.8s PASSED。详见[附录 B](#附录-b本机实测记录与时间线)。另外，在一台 Apple Silicon Mac（Apple M2 Pro，macOS 26.6.2）上用社区移植版 `punnerud/rattle-macos` 已实测跑通完整 proved 构建与拒绝演示：`mylib::next(41)` 的契约证明通过、可执行文件退出码 42；把调用改成 `next(42)` 后被 AnTT 证明拒绝（`grind_qf` 目标失败），构建退出码 5 且不生成可执行文件，详见附录 B.5。该移植为社区维护、非 Anthropic 官方产物，证明检查的是 MIR，ARM64 后端/链接器/运行时仍为 trusted。

---

## 目录

- [1. 背景与定位](#1-背景与定位)
- [2. 基本语法](#2-基本语法)
- [3. 核心设计关键点](#3-核心设计关键点)
- [4. 与传统语言的区别：为什么它能提高代码准确性](#4-与传统语言的区别为什么它能提高代码准确性)
- [5. 设计灵感与历史谱系](#5-设计灵感与历史谱系)
- [6. 补充章节：生态、局限、FAQ 与展望](#6-补充章节生态局限faq-与展望)
- [7. 结论与评价](#7-结论与评价)
- [8. 视频制作建议](#8-视频制作建议)
- [附录 A：参考资料与源码索引](#附录-a参考资料与源码索引)
- [附录 B：本机实测记录与时间线](#附录-b本机实测记录与时间线)
- [附录 C：配套示例与视频讲稿](#附录-c配套示例与视频讲稿)

---

## 1. 背景与定位

### 1.1 发布与项目概况

据公开媒体报道，Rattle 于 **2026-12-17** 在 GitHub 开源（仓库 `anthropics/rattle`，Apache-2.0，版权 `Copyright 2026 Anthropic PBC`），由 Sujay Jayakar、Ben Driscoll、Rohan Yadav 三人主导开发；项目定位是"类 Rust 的依赖类型系统编程语言"，发布即为 research preview，不维护、不接受外部贡献、未做安全审计〔公开；作者信息来自媒体，仓库未列作者名单〕。公开报道称上线数小时约 7,000 star，至 12 月 20 日 24,000+ star，讨论集中在"是否威胁 Rust"和"为 AI 写代码做形式验证"〔公开〕。**本报告的技术内容全部以仓库文档与源码为准。**

仓库主要目录〔仓库〕：

| 目录 | 内容 | 大约规模〔实测统计〕 |
|---|---|---|
| `rattle/` | 语言、编译器、程序逻辑、标准库、示例、测试、文档 | 约 930 MB；约 8,000 个 `.rt`、20,000+ 个 `.antt`（含 `third_party` 链接与测试） |
| `antt/` | 依赖类型论证明助手 AnTT、标准库、Mathlib 翻译、端口库、工具 | 约 514 MB；约 1,600 个 `.rs`、20,000 个 `.antt`（含 `third_party`） |
| `x86-model/` | x86 处理器与 Linux 进程的 Lean + AnTT 形式模型、可执行解释器与示例 | 约 15 MB |
| `skills/` | 按 Agent Skills 格式给 AI 编程工具的 `rattle`、`antt` 两份技能说明 | 约 80 KB |

核心代码量〔实测 `wc -l`，含注释与测试，`third_party` 未全计入〕：Rattle 编译器约 12 万行 `.rt`，Rattle 程序逻辑约 39 万行 `.antt`，Rattle 标准库约 21 万行 `.rt`。这些数字说明它是一个**工程投入不小的完整系统**，而不是论文原型；但仍是"预览版"。

### 1.2 为什么此时出现：面向 AI 写代码的时代

仓库开篇直接把动机写出来：Rattle 的目标是支持"高性能、通用程序 + 强正确性保证 + 相对小的可信代码库"，设计要能扩展到大型代码库并随模型智能提高，让更聪明的模型参与机械化证明；原话是：**"we believe formal verification of programs is a critical technology for enabling the correct and secure development of software when LLMs write most code."**（当 LLM 写大多数代码时，程序形式化验证是使软件正确且安全的关键技术。）〔仓库 `README.md`〕

除了这个愿景，仓库还提供了一整套"为 agent 准备"的工程细节〔仓库〕：

- 仓库根目录自带 `skills/rattle/SKILL.md` 与 `skills/antt/SKILL.md`，教 AI 如何写契约、看 open goals、补证明，并明确禁止"靠削弱契约/加强 `requires`/加 `proved = False` 骗过构建"。
- AnTT 的隐式参数与 instance 求解**优先选择行为可预测的算法**（宁可让用户多写标注），不追求最强但不可预测的搜索；没有 Lean 式可变 goal state；tactic 是项（term）而不是脚本；带有交互式空洞（`?` / `{! e !}`）和错误即数据的设计。
- 类型检查按声明级并行与缓存（early cutoff），定义默认不透明（opaque）以避免意外展开破坏缓存；这些机制直接服务大规模、频繁迭代的证明开发。
- 仓库展示了规模验证：将几乎全部 Lean Mathlib 翻译为 AnTT 库并检查超过 **230,000 条定理**（冷启动约 6 分钟/16 核，preliminary）；将一篇基于 Levent Alpöge 与 Claude 的广义黎曼猜想（GRH）Lean 证明翻译为约 **1.4 GB** AnTT 证明项并检查（**未经同行评审**）。
- 2026 年 12 月，Anthropic 的 AI agents 参与了 AnTT 新内核/elaborator 的编写、以及对 Rattle 前端、trait solver、后端、契约的审计与攻击〔仓库 `antt/docs/overview.md`、`THREAT_MODEL_DETAILS.md`〕。

〔分析〕需要注意一个张力：**LLM 降低了"写证明"的成本，但同样可能生成"看起来合理却更弱/有歧义的规格"或投机取巧的证明**。Rattle 的答案是把信任交给小内核与验证器（编译不过就是不过），而不是相信代码作者；但"规格是否符合真实意图"仍需人类审阅——这是本报告反复强调的主题。

### 1.3 本报告的结构与证据分级

本报告按用户提出的五个核心问题组织，并补充了生态/局限/FAQ/视频建议：

1. **基本语法**（第 2 章）
2. **核心设计关键点**（第 3 章）
3. **与传统语言的区别，为什么能提高代码准确性**（第 4 章）
4. **设计灵感：以前有没有这类语言**（第 5 章前半）
5. **为什么以前没被发明/没有流行**（第 5 章后半）
6. **补充内容**（第 6 章：现状、局限、性能、生态、上手、FAQ、开放问题、术语；第 7–8 章：结论与视频建议）

证据分级：

- **仓库文档/源码**是最权威来源，正文用〔仓库〕和路径标注；
- **媒体信息**只用于发布时间、作者、社区热度等非技术事实，标〔公开〕；
- **本机 Docker 环境**的实际状态只有少量〔实测〕（镜像/容器/自举日志），在附录 B.1–B.4 记录；
- **Apple Silicon macOS 社区移植版**的 proved 构建与拒绝演示是〔实测-macOS〕，在附录 B.5 记录（非官方移植、证明对象为 MIR）；
- **官方源码构建没有在本机完成的端到端验证示例**，一律说明"仓库测试/文档示例，本机未跑"，绝不写成"官方构建已跑通"。

---

## 2. 基本语法

> 本节面向"想看懂 Rattle 代码、准备做视频讲解"的读者。语法细节的完整规则在仓库 `rattle/docs/REFERENCE.md`（528 行）；入门导读是 `rattle/docs/GUIDE.md`（285 行）。这里做系统性梳理，并附 8 个由浅入深的真实示例。

### 2.1 一句话总览

Rattle 的外观几乎就是 Rust：`fn`、`let`、`struct`、`enum`、`match`、`impl`、`trait`、泛型、闭包、`async`、`unsafe`、`mod`/`use`、`macro_rules!` 都在，连 `println!`、`Vec`、`String`、`Box`、`Option`、`Result`、`HashMap` 的写法都几乎一致〔仓库〕。官方原话是："如果你懂 Rust，Rattle 应该让你感到熟悉。"〔`GUIDE.md`〕

**最大的不同**：在类型系统无法证明代码安全的地方，Rattle **要求你提供证明**；同一套证明机制还可以用来证明代码功能正确〔`GUIDE.md`〕。具体体现在：

- 函数签名后可以写 **契约子句**（`requires` / `ensures` / 属性等），子句内容是 **AnTT 命题**，从不运行；
- 默认是**线性类型**：值必须恰好被消费一次，除非类型实现 `Drop` 或 `Copy`；
- **运算符不运行时检查**：`+`、`-`、`*`、`/`、`%`、移位、索引、切片、`as` 转换、浮点算术……每个都会产生证明义务；
- 代码、规格、证明分目录：`src/` 放代码与契约（`.rt`），`specs/` 放契约用的 AnTT 定义，`proofs/` 放证明，`lemmas/` 放可被其他 crate 导入的引理；
- 构建即验证：一次完整构建会检查所有证明（含 `#[test]` 函数），不通过就失败。

同时，它支持一个**Rust 方言**（`#![dialect(Rust)]` 或 `.rs` 文件）：在那里溢出/越界会 panic、浮点可以是 NaN、声明的类型默认可 drop，**可以不写任何契约和证明就获得"内存安全"判决**——这是给现有 Rust 风格代码的渐进入口〔`GUIDE.md`、`REFERENCE.md`、`tests/dialect/README.md`〕。方言是普通 Rattle 的"糖"（desugaring），借用检查器、MIR、逻辑和后端都只看到普通 Rattle；这层 desugaring 本身被信任（未证明，只靠测试）〔`tests/dialect/README.md`〕。

### 2.2 声明与表达式速查

| 结构 | 写法示例 | 说明 |
|---|---|---|
| 函数 | `fn normalize(word: &str) -> String { .. }`；`pub fn max(x: u8, y: u8) -> u8 ensures { .. } { .. }` | 支持 `where`、ghost 参数、契约子句；另有 `unsafe fn`、`asm fn`、`const fn`；`main` 可返回 `u8` 退出码 |
| 变量 | `let mut count = 0;`；`let (left, right) = (a / 2, b / 2);`；`let Ok(text) = read_input() else { .. };` | 与 Rust 相同 |
| 结构体 | `pub struct Even { n: u8, ghost even: { n % 2 ≡ 0 } }`；`#[derive(Drop)] struct Pause { is_over: bool }` | `ghost` 字段只存在于证明中 |
| 枚举 | `pub enum Expr { Const(i64), Un(UnOp, Box<Expr>), Bin(BinOp, Box<Expr>, Box<Expr>) }` | 线性枚举的 `match` 每个分支都必须消费其线性字段 |
| 匹配 | `match self { Expr::Const(n) => .. }` | 与 Rust 相同；match guard、`dyn` 较难证明 |
| trait / impl | `pub trait Score { ghost value: { Self → ℕ }; fn score(&self) -> u8 ensures { result ≡ value self.now }; }` | impl 不能额外加契约子句，契约写在 trait 的 ghost 成员上；手写 `PartialEq`/`Ord` 要证明定律（law）；支持命名 impl（`impl Ord for Point as ByX`） |
| 泛型 | `fn each_chunk<T, F>(..) where T: Send, F: Fn(usize, &mut [T]) + Sync` | 对满足 bounds 的所有类型只验证一次；编译器可只编译一次（Swift 式运行时类型信息）或特化（单态化只是优化） |
| 闭包 | `\|c\| c.is_alphabetic()`；带契约的闭包：`\|n: u8\| -> u8 requires { n < 9 } ensures { result ≡ n + 1 } { n + 1 }` | 调用 `F: Fn(u8)` 的闭包默认产生其 `requires` 证明目标，`F: Unconditional` 可免 |
| 模块/导入 | `mod flaws;`、`use std::fmt;`；契约内用 `ghost { from std.List use map };` | `specs/`/`proofs/` 文件用 AnTT 的 `from`/`use` |
| 宏 | `println!`、`format!`、`vec!`、`write!`、`assert!`、`panic!`、`matches!`、`unreachable!`、`simd_swizzle!`、`macro_rules!` | 没有过程宏、没有 `build.rs`；声明式宏可以写契约/ghost 成员，但被标为临时特性（`docs/MACROS.md`） |
| `async` | `async fn`、`async` 块、`async` 闭包 | `async` 块可带与 `async fn` 相同子句；future 通过 `&pin mut` 轮询；线性值不能跨 `await` 存活；没有 generator |
| `unsafe` | `unsafe { &*self.buffer.as_ptr().add(index) }` | **不是跳过验证**：标记借用检查器覆盖不到、需要在逻辑里证明安全的地方 |
| 属性 | `#[total]`、`#[never_panics]`、`#[unconfined]`、`#[partial]`、`#[derive(Drop)]`、`#[derive(Copy)]`、`#[test]` | 还有 `#[may_dangle]`、`#[derive_where(Drop)]` 等 |

**Rattle 相对 Rust 缺失/不同的特性**〔`GUIDE.md` §What is missing、`REFERENCE.md` §What is missing〕：没有 `static mut`、`union`、`repr(packed)`、枚举上的 `repr(C)`/128 位 repr、`asm!`、`core::arch`、`include_bytes!`、过程宏、构建脚本、包管理器；没有 unwinding（panic 直接 abort，`SIGILL`；栈溢出 `SIGTRAP`）；没有 generator；`GlobalAlloc`、`read_volatile`、`#[link]`、`extern "system"`、extern 块中的 static 也会被拒绝。标准库有大部分常用类型，但缺少较罕见的方法，且多数方法只有"安全"证明、没有功能契约。

### 2.3 类型系统要点

1. **所有权与借用（Rust 风格 + Polonius）**〔仓库〕：每个值有唯一所有者，可以借出多个 `&` 或一个 `&mut`；借用检查器跟随 Polonius 的 origin/loan/kill 模型，并**沿控制流路径分别追踪借据**，所以某个分支返回借用不会阻塞其他分支。借用检查器本身**不被信任**——它和证明生成器的输出最终由 AnTT 检查〔`THREAT_MODEL.md`〕。
2. **线性 / `Drop` / `Copy` 三分**〔`GUIDE.md`、`REFERENCE.md`〕：

   | 种类 | 值离开作用域时 | 说明 |
   |---|---|---|
   | 线性（默认） | **错误**：必须恰好消费一次 | 可用命名所有字段的模式消费；`match` 每个分支都要消费线性字段；`for` 会 drop 迭代器，线性元素用 `while let` |
   | `Drop`（仿射） | 编译器自动 drop，可运行自定义析构 `fn drop(&mut self)` | 破坏性析构后字段再 drop；有线性字段的类型不能实现 `Drop` |
   | `Copy` | 可自由复制（`memcpy`），无析构 | 与 Rust 类似 |

   类型参数**默认也是线性**的：泛型代码丢弃 `T` 需要 `T: Drop` bound。注意：线性不防泄漏——安全代码仍可把线性值留在 `static`、`Rc` 环或 `Slot` 里。Rust 方言把所有声明类型默认视为可 `Drop`（无需 derive），减轻迁移负担。
3. **`Pin` 是语言的一部分**：future 通过 `&pin mut` 轮询；`Pin<&mut T>`/`Pin<Box<T>>` 只是 `&pin mut T`/`PinBox<T>` 的别名；被 pin 的字段（标 `pin`）保持 pinned；`Unpin` 的规则比 Rust 更细；`pin!`、`Box::pin` 等存在〔`GUIDE.md`、`REFERENCE.md`〕。
4. **`SIMD`**：`Simd<T, N>`（`N` 为 ≤64 的 2 的幂）的运算符**不需要证明**：整数 lane 回绕、移位按宽度取模、浮点 lane 可产生任意 NaN；整数 `/`/`%` 除零会 panic。契约把向量看成 lane 列表，每个运算的单 lane 语义在 `Rattle.core.specs.Numbers.Simd` 中定义〔`REFERENCE.md`〕。
5. **每个类型都有确定大小**：`str`、`[T]`、`dyn Trait` 不是类型；`&[T]`、`Box<dyn Trait>` 是两字的库结构体，泛型项只有显式支持时才接收它们；库类型通过 `#[str_form]`/`#[slice_form]`/`#[dyn_form]` 等属性映射〔`REFERENCE.md`、`library/core/README.md`〕。
6. **泛型只验证一次，单态化只是优化**：编译器可以像 Swift 一样编译一次泛型、运行时传类型大小与方法表，也可以像 Rust 一样特化；验证只针对满足 bounds 的所有类型做一次。运行时类型表预留 256 MiB 地址空间（`table_space` 可调），类型过深（默认 128 层）、过大或自包含时可能在运行时 abort〔`GUIDE.md`、`REFERENCE.md`〕。
7. **trait 定律与命名 impl**：手写 `PartialEq`/`Ord`/`Hash` 需要在 `specs/Impls.antt` 写出其函数、在 `proofs/Impls.antt` 证明定律（如传递性）；derive 可以在支持的地方同时做这两件事；一个类型可以用 `impl Ord for Point as ByX` 多次实现同一 trait〔`GUIDE.md`、`REFERENCE.md`〕。
8. **线程与同步**：普通 `Mutex` 无需证明但可能死锁；`Mutex<T, Leveled>` 给锁数字级别，要求证明按从高到低加锁并释放每个 guard；只有 `main` 是 `#[total]` 的程序才证明无死锁（这种 `main` 不能读写，只能靠退出码输出）；`lock()`/`join()` 不需要 `unwrap()`；drop `JoinHandle` 会 detach 线程；`Relaxed` 原子操作在 Rattle 逻辑中按 acquire 或 release 处理〔`GUIDE.md`、`REFERENCE.md`〕。注意这比 Rust 的 `Relaxed` 语义更强、更容易证明，但也意味着不能把所有 Rust 并发直觉直接搬过来。

### 2.4 契约语法：Rattle 的灵魂

#### 2.4.1 最小的契约示例

```rattle
#[total]
pub fn max(x: u8, y: u8) -> u8
    ensures { result ≡ specs.larger x y }
{
    if x < y { y } else { x }
}
```

对应的 `specs/Lib.antt` 定义"较大者"：

```antt
from Prim.Native.Nat use ℕ
from native.Bool use ltb
from std.Bool use cond

abbrev pub larger : ℕ → ℕ → ℕ
larger x y = cond (ltb x y) y x
```

- `#[total]`：不 panic，并且（在无线程饥饿时）终止；系统调用可能阻塞，所以 total 代码不做 IO。
- `ensures { result ≡ specs.larger x y }`：若函数返回，返回值等于"x、y 中较大者"；`result` 是 `ensures` 里对返回值的称呼。
- 花括号里是 **AnTT 命题**，**从不运行**；AnTT 函数应用不加括号，`specs.larger x y` 相当于 `specs::larger(x, y)`。
- 闭包也可以带契约，写在返回类型之后、函数体之前：`let next = |n: u8| -> u8 requires { n < 9 } ensures { result ≡ n + 1 } { n + 1 };`

#### 2.4.2 契约子句与属性速查

| 写法 | 含义 |
|---|---|
| 无契约 | 无未定义行为；除通过参数/static 外不做自己的 IO；**但可能 panic，也可能永不返回** |
| `requires { P }` | 每个被验证的调用者必须证明 `P`；运行时**不检查** |
| `ensures { Q }` | 如果函数返回，则 `Q` 成立 |
| `#[never_panics]` | 不 panic |
| `#[total]` | 不 panic，且在无线程饥饿时终止；总代码不做 IO（除非外部函数公理声称返回） |
| `#[unconfined]` | 可以退出、可以做任意 IO（如 `println!`）；这样的 `main` 不能承诺什么，但可以有 `limited_to` |
| `#![total]` / `#![never_panics]` | crate 级默认；`#[partial]` 取消 `#![total]`（对 `main` 或类型的 derive 也可取消）；`#![total(derives)]` 跳过手写函数体 |
| `total_if { P }` / `panics_only_if { P }` | 条件化保证：若 `P` 成立则终止 / 若 panic 则 `P` 成立（`⊥` = 永不 panic） |
| `ensures 名字 { Q }`、`requires 名字 { P }` | 命名子句，目标名与调用者看到的事实名可预测（如 `.ensures.sum`） |
| `ghost p: { T }` | 只出现在契约/证明中的参数，由调用者的 `Invariants.antt` 给出 |
| `canceled { P }` | 用于 `async fn`：future 在就绪前被丢弃时 `P` 成立 |
| `requires io { .. }` / `always io { .. }` / `ensures io { .. }` | 关于调用者/函数自己的系统调用日志的契约（`io.old/new/log`）；`main` 的 `ensures io` 可含 `Exits` 等谓词 |
| `requires*` / `ensures*` | 原始内存所有权（`*` 表示 formula），需要手写证明（`BY_HAND.md`） |
| `spec { ... }` | 限制函数能做什么（例如排除堆 abort、限制系统调用），配合 `try_` 方法使用 |
| `prove! { 命题 };` | 在函数体里添加一个只供证明使用的目标；不是契约的一部分，不运行，也不能替代契约 |

#### 2.4.3 子句里的数学世界

契约子句使用数学值而不是机器值〔`GUIDE.md`、`skills/rattle/SKILL.md`〕：

- `u8`..`u64`/`usize` → `ℕ`（减法在 0 截断）；`i32` 等有符号 → `ℤ`，写作 `x <ℤ pos 100`、`x +ℤ pos 1`，`-5` 写作 `pos 0 -ℤ pos 5`；
- `bool` 是 `Bool`，不是命题，要写 `b ≡ true` 或 `result ≡ ltb a 3`；
- `Vec<T>`、`[T; N]` → `List T`；索引 `xs[i]` 给出 `get_elem? xs i ≡ Some v`，写入给出 `set xs i v`；
- `f64` → `Float`（默认 tactic 对它了解有限）；`&str`/`String`/`char` → 字节列表/`ℕ`；
- `&T` 在契约里写作 `x.now`；`&mut T` 写作 `x.old`（调用时）与 `x.new`（借用结束时）；`&mut [T]` 的 old/new 等长；
- 逻辑记号：`≡` 相等、`×` 且、`⊎` 或、`→` 蕴含、`¬` 非、`⊥` 假、`⊤` 真；
- 模式里的裸名字是**绑定变量**，所以 `Some LIMIT ↦ ..` 会匹配任意 `Some`——必须写 `Some types.LIMIT`（这是仓库列出的"误导性契约"之一，后面会再提醒）。

每个 crate 的契约命名空间由四部分组成：`specs`（crate 的 `specs/` 库）、`types`（编译器为 Rattle 类型/常量生成的 AnTT 定义）、`RattleGenerated.Prelude`（常用定义：`ℕ`、`List`、`length`、`take`、`get_or`、`cond`、`ltb`、`max` 等）、以及 `ghost { from .. use .. };` 显式引入的名字。**AnTT 文件本身默认什么都不导入**，连 `ℕ`、`≡`、`<` 都需要 `from` 显式写出；`×`、`→`、`⊥`、`¬`、`tt`、`absurd` 是内置的〔`skills/rattle/SKILL.md`〕。

#### 2.4.4 不变量与模型：`ghost` 字段与 `Model`

类型也可以有契约。`ghost` 字段表示**类型不变量**（invariant）：创建或修改该类型的值必须证明它，持有该类型的值可以假设它。`impl Model` 表示**数学模型**（model）：契约把这种类型看作什么数学值。例如文档中的 `Even`：

```rattle
use std::marker::Model;

#[derive(Drop)]
pub struct Even {
    n: u8,
    ghost even: { n % 2 ≡ 0 },
}

impl Model for Even {
    ghost Value = { ℕ };
    ghost Even = { λ n. n };
}

impl Even {
    #[total]
    pub fn new() -> Even
        ensures { result ≡ 0 }
    {
        Even { n: 0 }
    }
}
```

- `even` 是 ghost 字段，只存在于证明中，不占运行时空间；构造或修改 `Even` 的代码都必须证明 `n % 2 ≡ 0`。
- `Model` 让契约把 `Even` 看作 `ℕ`（`Value = { ℕ }`），并用 `λ n. n` 从字段算出该数学值；因此 `new` 可以只写 `ensures { result ≡ 0 }`。
- GUIDE 说明这个例子会留下两个目标，由 `proofs/Lib.antt` 的默认 tactic 证明。
- 类似地，`trait` 也能有 ghost 成员（如 `Score` 的 `ghost value`）；`std::slot::Slot<T>` 是"没有 flag 的 `T` 位置"，契约把它看作 `Option T`；`std::cell::Seen<T>` 是零空间快照，让不变量能谈论旧值〔`GUIDE.md`、`REFERENCE.md`〕。

> 诚实提醒：存在量词（如 `(it : types.Tally) × ..`）会**忽略结构体不变量**，必须把不变量写在旁边，否则证明可能"凭空造出"程序不可能持有的值〔`THREAT_MODEL_DETAILS.md` §Contracts that mislead〕。这类陷阱是规格必须人工审阅的原因。

### 2.5 证明文件与 AnTT 基础

#### 2.5.1 证明是"填充一个记录"

编译器为每个函数的每个目标生成一个记录类型（如 `needs.max-needs`），每个字段是一个证明义务；写证明就是构造该记录类型的值。`max` 的证明文件（`proofs/Lib.antt`）：

```antt
from RattleGenerated.Prelude use ThisTarget
mod proofs ⦃this_target : ThisTarget⦄ where

use Rattle.a.crate.needs as needs
from std.Logic use inl, inr

pub max {𝓁} : needs.max-needs {𝓁}
max = record { returns = λ known. elim known.if-x-y.branch [ inl way ↦ grind_qf | inr way ↦ grind_qf ] }
```

逐行解释：

- 前两行是固定样板：契约以 `target` 为参数，且带 universe level `𝓁`；`ThisTarget` 把它们接起来。
- `needs.max-needs` 是编译器生成的"目标记录类型"，`returns` 是其中一个字段（证明函数满足 `ensures`）。
- `λ known.` 的参数 `known` 装着当前可用的所有事实；`known.if-x-y.branch` 表示 `if x < y` 走了哪一支。
- `elim ... [ inl way ↦ .. | inr way ↦ .. ]` 相当于 `match`，分两种情况；每个分支里 `way` 是该分支的事实。
- `grind_qf` 是 tactic：从已知等式与算术事实出发搜索证明（不做归纳）。
- 通常还会在 `proofs/Lib.antt` 里写一行默认 tactic：`pub from Rattle.core.specs.Lemmas.Auto use auto as default_tactic`，它会尝试所有未被手写证明覆盖的目标。
- 未完成的部分写 `?` 或 `?name`，构建会在该处打印目标和上下文；`{! e !}` 是 probe，会检查候选 `e` 是否合适。最终 `bazel build` 或 `antt check` 必须退出 0，不能留洞。

#### 2.5.2 循环不变量与终止度量

循环不变量放在 `proofs/Invariants.antt`（`mod invariants ⦃this_target : ThisTarget⦄ where`），循环名取自 `for` 变量或 `while`/`loop` 条件中的第一个变量（也可用标签 `'scan: while` 命名）。例如 `REFERENCE.md` 中的 `count_above`：

```rattle
#[total]
fn count_above(readings: &[u32], limit: u32) -> usize
    ensures { result ≡ specs.above limit readings.now }
{
    let mut count = 0;
    for &x in readings {
        if x > limit {
            count += 1;
        }
    }
    count
}
```

```antt
abbrev pub count_above {𝓁} : count_above-given {𝓁, _}
count_above = record {
  loop-x = λ now. (now.count + above now.limit now.x-iterator ≡ above now.limit now.readings.now) × (now.count + length now.x-iterator ≤ length now.readings.now);
}
```

第一半不变量给出 `ensures`，第二半说明 `count` 不会溢出。`for` 循环通常自动能证终止；`while`/`loop` 在 total 代码里还需要 `loop-i-measure`（一个每轮严格递减的度量），递归的 total 函数需要给出 `f-size`。tactic **不做归纳**：归纳要通过递归引理（分情况并递归调用）实现，再把引理加入 `default_tactic` 或 `grind` 的列表〔`skills/rattle/SKILL.md`〕。

#### 2.5.3 AnTT 速览（契约与证明所用的语言）

AnTT 是预可预测 Cartesian cubical 类型论的证明助手，语法受 Agda/cooltt 影响：Unicode、布局缩进、`data`/`record`/`abbrev`、`λ`、`→`、`≡`、`×`、`Σ`、路径（path）、高阶归纳类型（HIT）、univalence〔`antt-README.md`、`antt/docs/overview.md`〕。对本报告，记住这些要点即可：

| 概念 | 写法/说明 |
|---|---|
| 函数/定义 | 签名 + 子句或 `name = term`；`abbrev` 处处展开；普通定义默认闭（opaque），要 `unfolding f` 才展开；`unfoldable pub` 允许其他模块展开 |
| 数据类型 | `data Bag : Type 0 where ...`；支持索引、`mutual`、higher inductive type（路径构造子） |
| 记录/元组 | `record { f = e; ... }`；`A × B` 是匿名 record，`(x : A) × B x` 是 Σ；扁平 `.0 .1 .2` |
| 模块/导入 | `from M use a, b as c`、`use M.N`、`mod`、`pub`；`mod _ (params) where` 是参数化块 |
| 等式/路径 | `≡` 是路径类型；`refl`、`sym`、`p ∙ q`、`ap`、`subst`、`fun_ext` 等 |
| 证明项 | 证明就是类型为命题的项；`elim` 是消去子；`record`、`λ`、`let` 都是项 |
| 空洞/探测 | `?` / `?name` 显示目标；`{! e !}` 检查候选是否合适 |
| 常见 tactic | `rw` 重写、`simp` 反复重写、`grind`/`grind_qf` 等式+算术+分支搜索、`omega` 线性算术、`cc` 同余闭包、`search`、`assumption`、`hlevel`、`first_of`；都**不做归纳** |
| 经典公理 | 默认无公理；需要时在 Bazel 规则列 `axioms = ["Prim.Axiom.lem", "Prim.Axiom.ac"]`（LEM/选择），每个上层 crate 都须列出；逻辑/标准库/编译器自身不用公理 |
| 代码规模 | AnTT 项目约 50 万行；主内核（`kernels/judge`）约 1.7 万行；elaborator 约 41 万行；两套内核：快内核 `judge` 给 `antt check` 判定；慢内核 `proved` 由 `antt-core` 重查，规则经 Aeneas 翻译到 Lean，已验证"其自身规则下无公理的定义集合有模型"，但证明未公开、不覆盖主内核 |

一个展示 HIT 的 AnTT 小例子（`antt/README.md`）：用路径构造子声明 `Bag` 是"无序的"，然后证明 `sum` 与交换一致：

```antt
from std.Nat use add_left_comm, zero, ℕ, ◌+◌
from std.Path use refl, ◌≡◌

infixr 5 ◌∷◌
data Bag : Type 0 where
  [] : Bag
  ◌∷◌ : ℕ → Bag → Bag
  -- A path constructor establishing that `Bag` is unordered
  swap : (x y : ℕ) (xs : Bag) → x ∷ y ∷ xs ≡ y ∷ x ∷ xs

sum : Bag → ℕ
sum [] = zero
sum (x ∷ xs) = x + sum xs
-- Goal               : sum (x ∷ y ∷ xs) ≡ sum (y ∷ x ∷ xs)
-- Goal (normal form) : x + (y + sum xs) ≡ y + (x + sum xs)
sum (swap x y xs i) = add_left_comm x y (sum xs) i

total : sum (7 ∷ 8 ∷ 9 ∷ []) ≡ 24
unfolding sum
total = refl
```

注意最后两行：`sum` 默认对证明是闭合的，必须写 `unfolding sum` 才能让 `refl` 计算它。这种"默认不透明 + 受控展开"是 AnTT 为缓存与可预测性做的核心设计（详第 3 章）。

### 2.6 运算符即证明义务（默认 Rattle）

**默认 Rattle 中这些运算符没有运行时检查，每个都会产生证明义务**〔`GUIDE.md`、`REFERENCE.md`〕：

| 写法 | 必须证明 |
|---|---|
| `a + b`、`a - b`、`a * b`、`-a` | 不溢出（含无符号下溢、有符号 `MIN` 取负等） |
| `a / b`、`a % b` | `b ≠ 0`，且商不溢出（如 `MIN / -1`） |
| `a << n`、`a >> n` | `n` 非负且小于 `a` 的位数 |
| `a[i]` | `i` 在界内 |
| `&a[i..j]` | 区间在界内；对字符串还要求落在字符边界 |
| `n as u8` | 数值放得下（`usize` 可能是 32 位，除非 crate 声明 `#![targets("x86_64-linux")]`） |
| `f32` / `f64` 的算术（以及 `f64::sqrt`） | 结果不是 NaN |

**逃生口**〔`GUIDE.md`、`REFERENCE.md`〕：要回绕用 `wrapping_add`/`wrapping_sub`/`wrapping_mul` 等；要允许 NaN 用 `std::num::MaybeNan<f64>`；浮点到整数用 `num::casts::FloatCast`（饱和转换）；`Simd<T, N>` 的 lane 运算符不产生这些义务（整数回绕、浮点可 NaN、除零 panic）。注意只有运算符和 `f64::sqrt` 有 NaN 目标：`mul_add`、`hypot`、迭代器 `sum`、泛型 `Add` 等仍可能产生 NaN，所以"已验证程序中的 `f64`"仍可能是 NaN；浮点参数本身也可以是 NaN，默认 tactic 甚至不能自动证明 `a * 2.0`〔`REFERENCE.md`〕。

**Rust 方言**则把这些改写成运行时检查（溢出/越界会 abort，cast 截断/饱和，浮点可 NaN），不产生证明义务；但常量/static 仍保留 Rattle 的运算符目标（细节见 `tests/dialect/README.md`）。常量、数组长度等编译期求值的东西是**运行**而不是证明：其调用不证 `requires`、不假设 `ensures`，证明只看到最终值，且最终值要满足类型不变量〔`REFERENCE.md`〕。

### 2.7 crate 布局与 Bazel 规则

一个 Rattle crate 的目录约定〔`GUIDE.md`、`REFERENCE.md`〕：

```
my_crate/
├── BUILD.bazel
├── src/
│   ├── main.rt        # 二进制 crate 的根；library 用 lib.rt
│   └── ...
├── specs/             # 契约用 AnTT 定义，Lib.antt 为入口
├── proofs/            # 证明，Invariants.antt 为循环不变量/度量
└── lemmas/            # 可被其他 crate 导入的引理
```

`BUILD.bazel`：

```python
load("@rattle//bazel:rules.bzl", "rattle_binary")

rattle_binary(
    name = "program",
    deps = ["@rattle//library/std"],
)
```

- 规则名（到第一个 `.` 前）就是 crate 名；一个 crate 的 `src/`、`specs/`、`proofs/` 由同一个 Bazel 包提供，需要证明的库与使用它的二进制通常各占一个文件夹〔`REFERENCE.md`〕。
- 规则常用属性：`deps`/`test_deps`、`o3`、`whole_program`、`profile`、`fuel`、`stack_size`、`processor`、`const_eval`、`proved`、`unproved`、`axioms`、`logic`、`sliced`、`large`/`proof_megabytes`、`threads` 等〔`REFERENCE.md` §A rule's attributes〕。
- **构建就是验证**：普通构建验证整个 crate（包括 `#[test]`），通过时通常不打印证明信息，只打印公理与异常选项提示；`NAME.verdict` 是验证后的可执行文件。**以 Bazel 退出码为准**——构建失败后 `verdict` 文件可能仍是上一次成功构建留下的〔`REFERENCE.md`〕。
- 快速迭代：`bazel run //PACKAGE:NAME.dev` 只重查变化部分，可加 `-- --only PREFIX` 限定函数；它**不给最终 verdict**，最终仍要完整构建。`rattle build --unproved` 完全不依赖 Bazel，支持 `--incremental` 与 `--watch`，但**没有任何保证**（连安全代码都可能损坏内存）〔`GUIDE.md`、`REFERENCE.md`、`rattle/README.md`〕。

> **本机与视频的实用命令**（待自举完成后执行）：
> ```sh
> docker exec rattle-dev bash -lc 'cd /workspace/rattle/rattle && echo hello | bazel run //tests/programs/cat'
> docker exec rattle-dev bash -lc 'cd /workspace/rattle/rattle && bazel test //tests/runner/stack:stack_test'
> ```
> 首次构建会检查逻辑与标准库，12 核约 5 分钟〔`rattle/README.md`〕。

### 2.8 由浅入深的真实代码示例

以下示例均来自仓库真实测试/示例或官方文档，完整文件已整理到 `examples/`（见[附录 C](#附录-c配套示例与视频讲稿)）。**本机已完成官方自举与冒烟测试，完整测试结果见附录 B；下列示例中 `fraction_arithmetic` 的期望输出来自 `expected.txt`，官方构建下逐项演示仍需按 `examples/README.md` 运行并以实际输出为准。**

#### 示例 1：普通 Rust 风格程序，无契约也通过安全验证（Rust 方言）

文件：`rattle/tests/first_programs/fraction_arithmetic/src/main.rt`（73 行，完整文件见 `examples/01_rust_dialect_fraction_arithmetic/`）。

```rattle
#![dialect(Rust)]

use std::fmt;
use std::ops::{Add, Mul};

#[derive(Debug, Clone, Copy, PartialEq)]
struct Fraction {
    num: i64,
    den: i64,
}

fn gcd(a: i64, b: i64) -> i64 {
    if b == 0 { a.abs() } else { gcd(b, a % b) }
}

impl Fraction {
    fn new(num: i64, den: i64) -> Self {
        assert!(den != 0, "denominator must not be zero");
        let divisor = gcd(num, den) * den.signum();
        Self { num: num / divisor, den: den / divisor }
    }
    fn to_f64(self) -> f64 { self.num as f64 / self.den as f64 }
}

impl Add for Fraction {
    type Output = Fraction;
    fn add(self, other: Fraction) -> Fraction {
        Fraction::new(self.num * other.den + other.num * self.den, self.den * other.den)
    }
}

impl Mul for Fraction {
    type Output = Fraction;
    fn mul(self, other: Fraction) -> Fraction {
        Fraction::new(self.num * other.num, self.den * other.den)
    }
}

fn main() {
    let a = Fraction::new(3, 4);
    let b = Fraction::new(5, -6);
    println!("{a} + {b} = {}", a + b);
    println!("{a} * {b} = {}", a * b);
    println!("Is 6/8 the same as {a}? {}", Fraction::new(6, 8) == a);
    let mut harmonic = Fraction::new(0, 1);
    for n in 1..=8 {
        harmonic = harmonic + Fraction::new(1, n);
        println!("H({n}) = {harmonic} (about {:.4})", harmonic.to_f64());
    }
    println!("{:?}", harmonic);
}
```

预期输出（`expected.txt`）：`3/4 + -5/6 = -1/12`、`3/4 * -5/6 = -5/8`、`H(1)..H(8)` 与 `Fraction { num: 761, den: 280 }` 等。

**展示要点**：这就是一段普通 Rust 风格代码——`struct`、`impl`、`Display`、运算符重载、`assert!`、`f64`——只加了 `#![dialect(Rust)]`，没有契约也没有 `proofs/`，就得到了"内存安全"判决。但这个判决**只说明安全**：程序仍可能 panic（`assert!`）、死循环或输出错误答案。这个例子非常适合视频开场说明"Rattle 不是让你一上来就写证明"。

#### 示例 2：带 `ensures` 的 `max` —— 最小契约/证明闭环

文件：`rattle/tests/programs/separate/a/`（完整 crate 在 `examples/02_max_contract/crate_a/`；包含 `max`、`best`、`Tally`、`async ready` 等）。核心三件：

```rattle
// src/lib.rt（节选）
#[inline]
#[total]
pub fn max(x: u8, y: u8) -> u8
    ensures { result ≡ specs.larger x y }
{
    if x < y { y } else { x }
}
```

```antt
-- specs/Lib.antt
from Prim.Native.Nat use ℕ
from native.Bool use ltb
from std.Bool use cond

abbrev pub larger : ℕ → ℕ → ℕ
larger x y = cond (ltb x y) y x
```

```antt
-- proofs/Lib.antt
from RattleGenerated.Prelude use ThisTarget
mod proofs ⦃this_target : ThisTarget⦄ where

use Rattle.a.crate.needs as needs
from Rattle.a.contracts use pause-future-Hidden
from std.Logic use inl, inr
from std.Path use refl

pub max {𝓁} : needs.max-needs {𝓁}
max = record { returns = λ known. elim known.if-x-y.branch [ inl way ↦ grind_qf | inr way ↦ grind_qf ] }
```

**展示要点**：`#[total]` + `ensures` 断言"返回值等于两个输入中较大者，且不 panic、会终止"；证明文件在比较分支上分情况，用 `grind_qf` 关闭。视频中可先删掉 `ensures` 或把函数体改成 `x`，展示验证器如何拒绝（具体输出需真实构建；预告）。

#### 示例 3：ghost 不变量 + `Model` 的 `Even`

文件：`rattle/docs/GUIDE.md` 文档示例（`examples/03_even_contract/even.rt`，非独立可构建 crate）。完整代码见 §2.4.4。**展示要点**：`ghost even: { n % 2 ≡ 0 }` 把"偶数"从命名约定变成类型不变量；任何构造/修改 `Even` 的代码都要证明奇偶性；`impl Model` 让契约把它看作自然数，于是 `new` 的 `ensures { result ≡ 0 }` 简洁明了。它阻挡的是"把奇数塞进只对偶数成立的算法"这类**功能不变量被破坏**的 bug，而不是内存错误——这正是"提高准确性"从内存安全走向功能正确的示例。

#### 示例 4：`Vec::at` —— 调用者证明越界，运行时无边界检查

文件：根 `README.md` 引用 `rattle/tests/programs/vec/vec/src/lib.rt`（片段见 `examples/07_vec_at/vec_at.rt`）。

```rattle
#[total]
pub fn at(&self, index: usize) -> &T
    requires { index < length self.now }
    ensures { specs.IsAt self.now index result.now }
{
    unsafe { &*self.buffer.as_ptr().add(index) }
}
```

**展示要点**：`requires` 要求每个调用者证明 `index < length self.now`；函数体里直接用 `unsafe` 裸指针偏移，**没有运行时边界检查**；`ensures` 说明返回的是第 `index` 个元素。这把"边界检查消除"从"依赖优化器能否证明"变成"语言级契约 + 对 unsafe 的分离逻辑证明"。

#### 示例 5：溢出/边界证明 —— `mod_rm` 与 `number`

文件：`rattle/examples/exprc/src/assembler.rt` 第 186–198 行（完整文件见 `examples/04_exprc_reference/assembler.rt`）。

```rattle
/// The byte that names a register, and either another register or more of the opcode.
fn mod_rm(reg: u8, rm: u8) -> u8
    requires { (reg < 8) × (rm < 8) }
    ensures { result ≡ 0xC0 + 8 * reg + rm }
{
    0xC0 + 8 * reg + rm
}

fn number(r: Reg) -> u8
    ensures { (result ≡ model.Gpr-number r) × (result < 8) }
{
    r as u8
}
```

**展示要点**：`mod_rm` 的 `0xC0 + 8 * reg + rm` 需要证明不溢出；`requires { reg < 8 × rm < 8 }` 恰好保证最大值 `0xC0 + 8*7 + 7 = 255` 落在 `u8` 内；`number` 里 `r as u8` 是转换义务，`ensures` 第一条把 Rattle 枚举寄存器映射到 AnTT 模型 `model.Gpr`（该文件的 `impl Model for Reg`），第二条给出 `< 8`，正好供 `mod_rm` 的调用者使用。**这就是"运算即证明义务"的最小教学样本**：每个 `+`、`*`、`as` 都有明确目标，而不是 release 时静默回绕。

#### 示例 6：循环不变式与终止度量 —— `little_endian`

文件：`rattle/examples/exprc/src/assembler.rt` 第 200–211 行；不变量在 `proofs/Invariants.antt` 第 99–105 行（见 `examples/04_exprc_reference/`）。crate 根有 `#![total]`，所以终止义务生效。

```rattle
pub fn little_endian(out: &mut Vec<u8>, mut width: u8, mut value: u64)
    ensures {
        (bytes : List ℕ) × (out.new ≡ out.old ++ bytes)
        × (as_bytes bytes ≡ model.bytes_of width value)
    }
{
    while width > 0 {
        out.push((value % 256) as u8);
        value /= 256;
        width -= 1;
    }
}
```

```antt
-- proofs/Invariants.antt（节选该函数对应记录）
abbrev pub assembler-little_endian : given.assembler-little_endian-given
assembler-little_endian = record {
  loop-width = λ now.
      (bytes : List ℕ) × (now.out.old ≡ now.args.out.old ++ bytes)
      × (as_bytes bytes ++ bytes_of now.width now.value ≡ bytes_of now.args.width now.args.value);
  loop-width-measure = λ now. now.width;
}
```

**展示要点**：循环名取自条件中的变量 `width`，所以字段是 `loop-width` 与 `loop-width-measure`；不变量说"已经写出的字节 `bytes` + 剩余待写字节恰等于初始要写的全部字节"；度量 `now.width` 每轮减 1 直到 0，证明 `#[total]` 要求的终止。循环体里的 `% 256`、`as u8`、`/= 256`、`-= 1` 全部有证明义务。

#### 示例 7：真实 AnTT 证明文件 —— `exprc` 顶层定理

文件：`rattle/examples/exprc/proofs/Compile.antt`（完整 18 行，见 `examples/04_exprc_reference/Compile.antt`）。

```antt
-- The theorem.
from RattleGenerated.Prelude use ThisTarget
mod Compile {𝓁} ⦃this_target : ThisTarget⦄ where
use Rattle.exprc.crate.needs {𝓁} as needs
from Rattle.exprc.crate.proofs.Expr {𝓁} use back
from std.Path use sym

pub interpret-returns : needs.interpret-returns-goal
interpret-returns it =
    let value = back it.eval.result it.eval.range in
    rw (it.push.ensures.value, it.to_string-text.ensures.value, it.cast_signed.ensures.value,
      sym it.eval.ensures.value, value)

pub compile-returns : needs.compile-returns-goal
compile-returns it = it.link.ensures.value _ (rw it.deref.ensures.value it.evaluate.ensures.value)
```

对应 `src/lib.rt` 的顶层契约是：`compile` 生成的 x86 Linux 可执行文件打印的内容，恰好等于解释器 `twin.interpret expr` 的输出（`ensures { Prints result (twin.interpret expr) }`）；`#![total]` 证明终止且不 panic（唯一失败方式是堆/栈耗尽）。证明按每个调用的契约逐步 `rw` 重写目标；未手写的目标由默认 tactic 关闭。`Prints` 是 x86 用户态模型 `Correct` 的一个实例，明确写出环境假设（`Ready`：启动参数、seccomp 允许 write/exit_group、描述符 1 打开；`writes_succeed` 环境）。

**展示要点**：让观众看到"顶层定理"其实就是**一行 `ensures`**，而证明文件只有十几行——复杂的是底下组合好的契约和逻辑；这正是"组合性"的体现。

#### 示例 8：`unsafe` 也验证 —— 分离逻辑手写证明

文件：`rattle/tests/programs/operations/src/main.rt` 与 `proofs/Lib.antt`（见 `examples/06_unsafe_operations/`；`docs/BY_HAND.md` 引用）。

```rattle
fn main() -> u8
    ensures { result ≡ 7 }
{
    let mut byte: u8 = 0;
    let start = &raw mut byte;
    unsafe {
        let address = addr(start);
        store(with_addr(start, address), 7);
        load(start)
    }
}
```

对应的证明是分离逻辑脚本（节选，完整见 `proofs.antt`）：

```antt
pub main-by_hand : goals.main
main-by_hand G B x uses _ _ =
    implementing src.main [] (goal_contract main-contract none B x)
      (known_by G B.callees goals.main-uses uses) refl refl
      λ _ _ _ _ _. do
        _ ← reserving "byte" "storage" refl
        is_place ← learn [ "byte" ] (room_place _ _)
        storing "byte" refl itself
        addressing refl is_place
        past_copies refl
        assigning refl
        past_copies refl
        assigning refl
        storing "byte" refl (points_room _ _ _)
        past_copies refl
        loading _ _ "byte" refl itself
        releasing "byte" "storage" refl (mono (points_room _ _ _) itself)
        returning refl
        leaving [] refl (Written.plain_result G (Ty.int u8) _ (Value.int u8 (pos 7)) λ _. refl)
```

**展示要点**：`unsafe` 不是"跳过验证的开关"；它把安全性交给分离逻辑证明——每一步 `reserving`/`storing`/`addressing`/`loading` 对应 MIR 操作，最终证明返回 7。对于需要 `unsafe` 的自定义数据结构/分配器，这是必须付出的证明成本。视频中不必逐行读，展示"安全代码自动生成证明，unsafe 代码需要手写分离逻辑证明"的对比即可。

---

## 3. 核心设计关键点

> 本章回答用户的第二个问题：**这门语言的核心设计关键点是什么？** 先给整体管线与信任边界，再逐条拆解 12 个设计点，最后总结 5 个最重要的取舍。

### 3.1 整体架构与验证管线

```
┌────────────────────────────────────────────────────────────────────┐
│  Rattle 源码 (.rt / .rs)                                            │
│  fn / struct / enum / impl / traits / async / unsafe + requires/ensures│
└──────────────────────────────┬─────────────────────────────────────┘
                               │ 解析、宏、名字/类型/trait 求解、借用检查（Polonius）
                               │ ⚠ 前端 trusted（源码表面语言尚无形式语义）
                               ▼
┌────────────────────────────────────────────────────────────────────┐
│  MIR（编译器中间表示，有完整形式语义）                                 │
│  函数 = 调用保持开放的树；契约 = 对一次运行的 pred（spec）             │
│  requires/ensures 是 partial 的糖；契约提升为 proof obligations        │
└───────────────┬────────────────────────────────┬───────────────────┘
                │ 生成 goals/needs/given         │ refinement 证明
                ▼                                ▼
┌──────────────────────────────┐   ┌──────────────────────────────────┐
│  AnTT 证明检查器               │   │  自研验证后端（多趟优化/codegen/   │
│  小内核重检每个证明项             │   │  x86 汇编器/链接/运行时/ABI 表）   │
│  fast kernel + proved slow kernel│   │  MIR → x86-64 可执行文件          │
│  并行/缓存/opaque/controlled unfold│   └───────────────┬──────────────────┘
└──────────────────────────────┘                   ▼
                                   ┌──────────────────────────────────┐
                                   │  x86-64 + Linux 形式模型 (x86-model)│
                                   │  x86-TSO 内存模型、系统调用、ELF 加载 │
                                   └──────────────────────────────────┘
```

关键点【仓库】：

- **证明是关于 MIR 的，不是关于源码的**：仓库明确说"MIR 有完整定义的形式语义；函数的契约被提升为 MIR 上的证明义务；编译器把 MIR 降到 x86 Linux 可执行文件，每个后端都会证明它们保持原程序的语义。**由于表面语言目前尚无形式语义，前端把 Rattle 源码编译为 MIR 的过程是 trusted**。"〔`README.md` §Overview、`THREAT_MODEL_DETAILS.md` 开头〕
- **程序逻辑**：`logic/semantics` 定义 MIR 语义；`logic/sep`、`logic/types`、`logic/assertions`、`logic/triples`、`logic/specs`、`logic/contracts`、`logic/guarantees`、`logic/typing` 等把函数契约、所有权、借用、并发、弱内存、浮点、IO、汇编、FFI 组织成证明体系；`logic/README.md` 说"A proof sees its callees' contracts and never their bodies. One theorem links the crates."（证明只看到被调函数的契约，看不到函数体；一个定理把各个 crate 链接起来。）
- **信任边界**（详见 §3.3）：借用检查器与证明生成器**不被信任**（它们的输出由 AnTT 检查）；被信任的是 AnTT 内核/elaborator/缓存、前端、MIR 语义与逻辑定义、定理陈述、标准库契约、x86/Linux 模型、驱动、`rattle` 可执行文件本身以及 Bazel 构建〔`THREAT_MODEL.md`〕。

### 3.2 十二个核心设计关键点

#### 关键点 1：契约即规格，编译器自动生成证明义务

函数签名后的 `requires`/`ensures` 是 AnTT 命题；编译器把每个函数契约与 MIR 提升为一组 **goal**，并生成 `needs`（需要证明的目标记录）与 `given`（调用者/不变量提供的事实）等 AnTT 模块。证明就是填这个记录；常见义务由借用检查器/证明生成器自动 discharged，剩下的由默认 tactic 或手写证明完成〔`GUIDE.md`、`rattle/README.md`〕。

- 读一个 crate 承诺什么：只需读契约、`specs/` 及其导入的 `lemmas/`；**不需要读 `proofs/`**，因为 AnTT 会检查证明〔`GUIDE.md` 开头〕。
- 契约按函数组合：调用者只知道被调函数的契约，不知道函数体；这是可扩展性的来源，也意味着**契约必须写够强**（写太弱也能通过，后面会讲）。
- 属性扩展了契约的能力：`#[total]`（终止 + 不 panic）、`#[never_panics]`、`#[unconfined]`（可 IO/退出）、`#[partial]`、`total_if`/`panics_only_if`、`canceled`（async 取消）、IO 契约、`spec { limited_to .. }` 效应限制等〔`GUIDE.md`、`REFERENCE.md`〕。

#### 关键点 2：运算符不做运行时检查，全部变成静态证明义务

`+`、`-`、`*`、`/`、`%`、移位、索引、切片、`as`、浮点算术都会产生义务（表见 §2.6）。这带来两个直接结果〔仓库 + 分析〕：

1. **安全性前移**：C/C++ 的 UB、Rust release 的静默回绕、越界 panic 在这里变成"构建期必须证明不溢出/在界内"；未证明就不生成可执行文件（`--unproved` 除外，而它无任何保证）。
2. **零运行时检查开销**：既然证明不越界，就不需要边界检查；`Vec::at` 的 `unsafe` 指针访问就是例子。想回绕/允许 NaN 时必须显式写 `wrapping_add`/`MaybeNan`，让"特殊语义"在源码可见。

代价：每个运算都要有可证明的不变量，或者改写；没有 `#[total]`/不变量时很多简单代码也写不下去。Rust 方言就是为此存在的减负入口（运算改成 panic 检查）。

#### 关键点 3：默认线性类型 + `Drop`/`Copy` 三分

Rust 默认是"仿射类型"（值可被丢弃但不可重复使用），Rattle 默认是**线性类型**（必须恰好消费一次）；只有显式 `#[derive(Drop)]`（可析构）或 `Copy`（可复制）才允许离开作用域〔`GUIDE.md`〕。

- 这让"必须被释放/必须被使用"的资源（锁 guard、文件句柄、future 等）进入类型系统；
- `Drop` 类型是仿射的，可以自定义析构；有线性字段的类型不能实现 `Drop`（否则可能泄漏/过早释放？规范直接禁止，避免析构后仍有未消费的线性字段）；
- 线性值不能跨 `await` 存活（future 可能在此被 drop）；
- 泛型参数默认线性，所以要丢弃 `T` 就必须有 `T: Drop` bound——比 Rust 的 `T` 隐含 `Sized` 更"资源敏感"。

#### 关键点 4：所有权/借用检查 + `unsafe` 同样验证

- 语法/类型系统/MIR/标准库跟随 Rust，借用检查器跟随 Polonius 并沿路径追踪 loan；借用检查器**不被信任**，其产生的证明由 AnTT 检查〔`rattle/README.md`、`THREAT_MODEL.md`〕。
- `unsafe` 标记"借用检查器不够、需要用逻辑证明安全性"的地方；**已验证构建中的 unsafe 代码与其他代码一起被证明**，因此"无 FFI 的已验证程序没有未定义行为"〔`rattle/README.md`、`GUIDE.md`〕。
- 对于原始指针/自定义容器/分配器，代码必须声明它拥有什么：`impl Owns`（`Value`、`decode`、`definition` 等）与 `requires*`/`ensures*` 等 starred clauses；分配器为每个块发放"一块、一个大小、一个对齐、一个释放权"的票据，`core` 的逻辑证明该规则排除 use-after-free 等〔`library/core/README.md`〕。
- 限制：验证无 UB 是 MIR 层面的，MIR 没有 Rust 的别名规则，堆越界/UAF/double free 由 `core/alloc/heap/global/std` 的契约排除；`unsafe` 手写分离逻辑证明成本高；某些库模块（`mem/unproved.rt` 等）尚未证明〔`THREAT_MODEL_DETAILS.md`、`library/core/README.md`〕。

#### 关键点 5：ghost 字段、`Model`、`Seen`/`Slot`、trait laws

- **类型不变量**：`ghost` 字段是只存在于证明中的命题；构造/修改时要证明，持有者可假设（Even 例）。`std::slot::Slot<T>` 让"部分初始化的数组"成为安全代码；`Seen<T>` 为不变量/模型提供"零空间快照"〔`GUIDE.md`、`REFERENCE.md`〕。
- **数学模型**：`impl Model` 规定契约如何看这个类型（例如 `Even` 看作 `ℕ`），让契约保持数学简洁；trait 可以有 ghost 成员作为规范的一部分〔`GUIDE.md`、`REFERENCE.md`〕。
- **trait laws**：手写 `PartialEq`/`Ord`/`Hash` 必须证明定律（如传递性、相等则同哈希），否则 `HashMap`/排序等库契约无法使用；Rust 方言的 loose 比较没有定律（但只证明安全）〔`GUIDE.md`、`tests/dialect/README.md`〕。
- **trait 的 ghost 规范**：impl 不能额外加契约，契约写在 trait 的 ghost 成员/方法上（如 `Score` 的 `ghost value`），避免 impl 之间契约不一致。

#### 关键点 6：AnTT——面向规模化与 Agent 的依赖类型证明助手

AnTT 不是"又一个 Lean/Agda 复刻"，它有明确的设计选择〔`antt/README.md`、`antt/docs/overview.md`、`skills/antt/SKILL.md`〕：

1. **理论**：预可预测 Cartesian cubical type theory（cooltt 式 cofibration/extension types、V types、Cavallo–Harper 索引 HIT），`data` 支持索引、`mutual`、高阶归纳类型（商类型、截断）；`record` 带 η；有计算的 univalence；`Id` 与精确 `J`；经典公理（LEM/choice）可按项目启用。**故意不做** `Prop`/irrelevance、K/UIP、cumulativity、coercions、tactic scripts、宏与反射、copatterns 等；嵌套类型/coinduction/一般递归需要绕行（或用库里的 M-types/well-founded recursion）〔`antt/docs/overview.md`〕。
2. **默认不透明 + 受控展开（controlled unfolding，Gratzer 等）**：定义默认关闭，必须 `unfolding f` / `unfold f in e` 才展开；`abbrev` 处处展开；`unfoldable pub` 允许跨模块展开。好处是缓存稳定（编辑 `f` 的子句只重检 `f` 与展开它的声明），以及可预测的求解；比 Lean 的 `opaque`/`@[irreducible]` 更系统化〔`antt/README.md`、`overview.md`、`primer-language.md`〕。
3. **声明级并行 + 缓存 + early cutoff**：类型检查按声明/声明组并行并缓存，考虑"是否展开了被调用者"；`-j` 线程池把模块与证明当作任务；冷启动检查近全部 Mathlib 声明约 6 分钟/16 核（preliminary）。缓存也在 trusted base 中（见局限）〔`antt/README.md`、`antt/docs/parallelism.md`、`overview.md`〕。
4. **tactic 是项，没有可变 goal 状态**：`rw`、`simp`、`grind`、`omega`、`search` 等是占在期望证明位置的项，可依赖期望类型与上下文，但没有 Lean 式可变的全局 proof state；`omega`/`grind` 也不是被信任的 SMT 黑盒，它们生成证明项后仍由内核检查；它们**不做归纳**〔`antt/README.md`、`overview.md`、`skills/antt/SKILL.md`〕。
5. **小内核 + 两套实现**：主内核 `kernels/judge` 约 1.7 万行（只含 eliminators、无 metavariable），重检 elaborator 和 tactic 写出的每个项；慢内核 `kernels/proved` 由 `antt-core` 重查已完成文件，其规则经 Charon/Aeneas 翻译到 Lean，带一个未发表的定理："其自有规则下、无公理且无 trust 的已接受定义集合有模型，因此不证明 `⊥`"。注意该定理不覆盖主内核、也不覆盖带公理的库（如经典 Mathlib 翻译）；作者称它不是独立法官〔`antt/README.md`、`overview.md`、`antt/docs/kernel/proved.md`〕。
6. **面向 agent 的可预测性优先**：隐式参数/instance 求解选择更可预测、有时需要用户补标注的算法；空洞打印完整目标；错误是数据；`antt print` 可打印内核真正接受的项（用于核对"文本是什么意思"）；`antt info`/`type`/`nf` 辅助探索；有 LSP（但没有官方编辑器客户端和 Unicode 输入法）〔`antt/README.md`、`overview.md`、`antt/docs/tooling.md`〕。
7. **规模与可信度自述**：AnTT 约 50 万行；2026-12-16 计数主内核 17,238 行、elaborator 410,123 行；"三个月大，两个内核与 elaborator 核心只有几天/几周历史，无外部人员逐行审阅"；自 2026-08-31 以来公开记录 591 个 wrong yes（下界）、31 次错误陈述被接受、8 个 open（详见局限章节）〔`antt/docs/overview.md`〕。

#### 关键点 7：验证后端——从 MIR 到 x86-64 Linux 可执行文件的语义保持

这是 Rattle 区别于 Verus/Creusot/Dafny/SPARK 等"只到 MIR/源码级"验证系统的关键〔分析 + 仓库〕：

- **MIR 语义**：`logic/semantics` 定义参数化目标、抽象字节、指针 = 地址 + provenance；借鉴 MiniRust、Miri、Interaction Trees（调用是开放操作、递归由 handler 处理）、Choice Trees（非确定性选择为节点）、VIP（暴露 provenance）、WebAssembly（blocks/loops/exit by depth）、IEEE 754 浮点（NaN bits 作为选择）、弱内存（acquire/release 作为消息与视图）〔`README.md` 致谢、`RELATED_WORK.md`、`logic/README.md`〕。
- **后端各趟都有证明**：优化、baseline/optimizing codegen、x86 汇编器、链接、运行时、ABI/layout/tables；证明遵循 CompCert/Concurrent CompCert 的 simulation、Cho et al. PLDI 2022 的"顺序推理"（后端只需看单线程，内存在同步点变化）、x86-TSO 的 store buffer；结论是 `IsBuiltFrom`：如果生成 verdict 可执行文件的函数返回字节，这些字节满足该谓词〔`THREAT_MODEL_DETAILS.md` §What the compiler's own proofs say、`RELATED_WORK.md`〕。
- **main 的契约落到模型**：`logic/guarantees` 通过 adequacy 定理把程序定理连到 `main` 的契约；`exprc` 的 `Prints`、`zlib` 的 `Exits`/`Compresses` 等就是 `main` 的 IO 契约映射到 x86/Linux 模型的结果〔`exprc/README.md`、`zlib/README.md`、`logic/README.md`〕。
- **内联汇编也验证**：`asm fn` 有契约、机器码和 Rattle body，二者都被证明等于规格中的 twin；zlib 的 AVX-512 kernel、ray tracer 的 AVX2/AVX-512 kernel 都是验证过的〔`zlib/README.md`、`ray_tracer/README.md`、`logic/assembly/README.md`〕。
- **信任边界**：只有 MIR → 可执行文件这一步被证明；最终 `rattle` 可执行文件本身没有被验证（静态链接了未验证的 AnTT 和 musl，且 `bootstrap.sh` 构建它时不查证明）。对无 `async`/汇编/FFI 的程序，可以用 AnTT 单独重查证明（`bootstrap/recheck`、`antt-core`）再用 bootstrap 后端编译，以避免"编译器检查自己的证明"的自举循环〔`rattle/README.md`、`bootstrap/README.md`、`THREAT_MODEL_DETAILS.md`〕。

#### 关键点 8：并发、异步、终止与死锁自由

- **Leveled Mutex**：`Mutex<T, Leveled>` 有数字级别；代码必须证明按高→低顺序取锁、每个 guard 被释放；持锁期间每次调用都必须是 total（抓重复取锁、持锁丢 `Waker`）；只有 `main` 是 `#[total]` 的程序才证无死锁（这种 main 不能 IO）〔`GUIDE.md` §Threads、`REFERENCE.md`〕。
- **线程 account**：spawn 时把 `running` 的份额交给子线程；`main` 返回时必须交回所有份额；total `main` 要让所有绑定结束的子线程返回；可 detach 的程序不保证其他线程返回〔`logic/README.md`〕。
- **终止**：total 函数必须有递减 measure（循环 `loop-*-measure`、递归 `f-size`、跨模块/回调的 measure）；终止定理针对**公平运行**（每线程获得轮次、每次写最终可见），且假设"被计为 setback 的回答在整次运行中有限次"、假设未列出的调用返回；系统调用可能阻塞因此 total 不做 IO；读文件到 EOF 要假设输入有限〔`logic/README.md` §Limits〕。
- **弱内存**：断言依赖线程所见；内存只能通过 release/acquire 易手；`Relaxed` 原子在 Rattle 逻辑中按 acquire/release 处理；有 `history_row` 用于需要写顺序/线程所见的协议。**不证明 `SeqCst` 的顺序一致性（SC）**；x86 映射只在小程序上测试；原子需按大小对齐〔`logic/README.md`、`GUIDE.md`〕。
- **async**：`async` 块可有契约；`canceled` 描述 future 在就绪前被 drop；`#[total] async fn` 只保证每次 poll 返回，不保证 future 最终完成；没有保证 future 会 ready（需要新的 poll 契约才能证明 total executor）；future 的 `Send`/`Sync` 由参数与跨 `await` 持有值决定，但测试不看生命周期，编辑函数体可能破坏调用者〔`REFERENCE.md`、`logic/README.md`〕。
- **Pin 是语言级**：`&pin mut` 轮询、`pin` 字段、`Unpin` 条件都进入类型与证明，而不是库约定〔`GUIDE.md`、`REFERENCE.md`〕。

局限性（很重要）：普通 `Mutex`/`Condvar`/`Once`/`mpsc`/stdout 的丢失唤醒可能挂起；服务器是 partial 循环外包 total 调用，不保证响应或不死锁；可 detach 程序不保证线程返回；锁层级是数字，无法表达 lock coupling；带 timeout 的等待不排除丢失唤醒；`async` 不保证完成〔`logic/README.md` §Termination and deadlock〕。

#### 关键点 9：自举——从 AnTT 到逐字节一致的两轮 O3

自举流程〔`bootstrap/README.md`、`rattle/README.md`〕：

| 阶段 | 由谁构建 | 产物 |
|---|---|---|
| 0 | Cargo（Rust） | AnTT（Rust 实现，trusted） |
| 1 | AnTT | 慢编译器（无 prover）：AnTT 运行一个"用 AnTT 写的迷你 Rattle 编译器"——reference 前端（未验证）+ `backend/` 简单后端（验证过，复用主编译器的 refinement 定理，AnTT 直接检查证明） |
| 2 | Stage 1 | 完整编译器 |
| 3 | Stage 2 | dev 构建（快到能跑 O3） |
| 4 | Stage 3 | O3 构建 |
| 5 | Stage 4 | 另一个 O3 构建，必须与 Stage 4 **逐字节一致** |

- 这复刻了 rustc 式的固定阶段自举；健康运行可以沉默一小时；结束时产物在 `build/rattle`。
- 最终 `rattle` 可执行文件**没有被验证**（静态链接未验证的 AnTT 与 musl，且构建时未检查证明）；`bootstrap/README.md` 明确列出信任：AnTT 与 Rust 工具链、未验证的 reference 前端、MIR 语义与 x86/Linux 模型、驱动 shell 脚本。
- 自举后端定理也假设"reference 的 MIR 永不 fault"（未证明），且 reference 前端不定义语言、只是 best effort 跟随并列出已知错误〔`bootstrap/BACKEND.md`、`reference/README.md`〕。

#### 关键点 10：性能工程设计——快编译与快二进制的机制

**目标**〔`README.md`〕：debug 构建比 Rust 快 10 倍；增量模式编辑到二进制 < 100ms；O3 后端与 LLVM O3 竞争。

**支撑机制**〔仓库〕：

- 每次普通构建重检整个 crate 的证明，因此提供 `.dev` 增量（只重查改动、`--only PREFIX`）与 `rattle build --unproved --incremental/--watch`（跳过证明，无保证）；`[profile]`/`fuel`/`fuel = 0` 控制 dev 构建优化与内联（调试/分析）。
- AnTT 声明级并行/缓存/early cutoff/opaque default/controlled unfolding，减少编辑后的重检范围。
- 后端起自对标 LLVM 的优化趟、Swift 式泛型一次编译 + 可选特化、Zig 式 data-oriented 编译器设计、Mimalloc 分配器、profile-guided 优化、`whole_program`、内联汇编 kernel 等。
- 已验证的示例性能（**均为官方 preliminary、非独立复现**）：zlib 的三种实现满足同一规格，整文件解压约 1.5× libdeflate（held-out 42 文件、Zen 5、缺 streaming/preset dict）；ray tracer 大场景耗时约 0.9–1.0× Intel Embree 4.4、小场景 1.2–1.6×，BVH 构建慢 4–5×（旧编译器、benchmark 未入库）。
- **注意**：本报告没有找到"debug 比 Rust 快 10×"、"增量 <100ms"、"O3 直接对比 LLVM O3"的公开实测数据表；应把它们视为**设计目标**，而非已验证结论〔分析〕。

#### 关键点 11：面向 AI/agent 的工作流

- 仓库提供两个 Agent Skills；Rattle skill 的循环是：写 spec/代码/契约 → `bazel run //PACKAGE:NAME.dev` → 读打印出的 open goals 与可用事实 → 改不变量/加引理/补证明 → 直到完整 `bazel build` 退出 0；并明确要求**不得靠弱化契约、加强 `requires`、加 `proved=False`/`unproved`/`axioms` 来通过**〔`skills/rattle/SKILL.md`〕。
- AnTT 设计：可预测的隐式/instance 求解、tactic 是项、无可变 goal、空洞显示目标、错误可操作、`only` 限制搜索、`antt print` 核对陈述、声明级缓存并行、面向大库规模〔`antt/README.md`、`overview.md`〕。
- 规模展示：Mathlib >230,000 定理翻译检查（约 6 分钟/16 核，preliminary）、GRH 1.4 GB 项检查（未经同行评审）。
- 风险：AI 也用于攻击/审计（发现前端约 40 个 bug、FFI/契约十余种问题）；agent 写证明仍可能依赖 tactic 的自动填充，而某些自动填充会随构建顺序改变公理读法；重要定理建议空缓存 + `antt-core` 慢内核重检〔`overview.md`、`THREAT_MODEL_DETAILS.md`〕。

#### 关键点 12：显式、可审计的保证边界

Rattle 文档最值得尊敬的一点是把"不保证什么"写得非常清楚〔`THREAT_MODEL.md`、`THREAT_MODEL_DETAILS.md`〕：

- 已验证构建（假设可信基正确）：对**任意输入、任意线程调度**无 UB；满足 `main` 契约；若 `main` 是 total 且网络公平/系统调用返回则终止。
- **不保证**：时间/内存用量/侧信道（constant-time、liveness 是 open question）；资源耗尽（栈/堆/线程/类型表/类型过大过深/自包含都可能 abort；后端定理允许任意调用栈溢出，因此"立刻栈溢出"的程序满足任何契约！文档甚至给出 `Vec::from_elem(0u8, !0); push(0)` 这种反例）；IO 契约描述系统调用而非磁盘最终内容；FFI 只到 MIR 且公理为真才成立；未证明构建（`--unproved`/`proved=False`）连安全代码都可能破坏内存。
- 对手模型：防御"写证明的人"（不能留洞、不能自加公理、spec 不能依赖 proofs），**不防御**恶意源码/specs/构建文件、恶意 Bazel 模块、伪造或过期的缓存、构建机器篡改、误导性契约。

### 3.3 什么被验证、什么被信任（可信基表）

| 部分 | 状态 | 依据 |
|---|---|---|
| 借用检查器、证明生成器 | **不 trusted**（输出由 AnTT 检查） | `THREAT_MODEL.md` §What is trusted |
| 契约/规格本身（含 `specs/`、`lemmas/`） | 需人工审阅；证明的是写下来的规格 | `THREAT_MODEL.md` 开头、`THREAT_MODEL_DETAILS.md` §Contracts that mislead |
| AnTT 内核、elaborator、缓存、与 Rattle 的接口 | **trusted**；主内核/elaborator 很新，无人逐行审阅；缓存被作者称为"最弱部分" | `THREAT_MODEL.md`、`antt/docs/overview.md` |
| 前端（解析/宏/名字解析/类型推断/trait 求解/借用检查→MIR/契约读取/方言） | **trusted**；表面语言无形式语义；已知静默错编与错误接受 | `THREAT_MODEL_DETAILS.md` 开头、§Known bugs in the front end |
| MIR 语义、程序逻辑定义、定理陈述（含后端 refinement 定理）、标准库契约 | **trusted**；标准库契约负责排除堆越界/UAF/double free | `THREAT_MODEL.md`、`THREAT_MODEL_DETAILS.md` 开头 |
| x86-64 与 Linux 模型 | **trusted**（Lean 版经测试、常跑在模拟处理器上；与真实系统一致是测试不是证明；已知漏掉某些罕见执行） | `THREAT_MODEL.md` §The machine、`x86-model/README.md` |
| 驱动（调用 AnTT、采纳结论、写可执行文件）、`rattle` 可执行文件、自举、链接的 AnTT/musl | **trusted**；后端源码有证明但运行的可执行文件未验证 | `THREAT_MODEL.md`、`bootstrap/README.md` |
| Bazel、规则、缓存、SHA-256 | **trusted**；预检查证明（`checked=take`）还信任其生产者 | `THREAT_MODEL.md`、`THREAT_MODEL_DETAILS.md` |
| FFI 外来函数 | 每个契约成为**公理**；一条假公理作废全部保证（含内存安全）；程序只验证到 MIR | `THREAT_MODEL.md` §With foreign code |
| 经典公理（`lem`/`ac`） | 显式启用、验证时打印；AnTT 与之相容是"预期但未证明" | `GUIDE.md` §Axioms、`THREAT_MODEL_DETAILS.md` |
| 构建失败 | 任一证明未闭合则构建失败（除非 `proved=False`/`unproved`） | `GUIDE.md`、`REFERENCE.md` |

### 3.4 最重要的 5 个设计取舍〔分析〕

1. **证明锚定在 MIR，而不是源码**。好处：MIR 有完整形式语义，契约/逻辑/后端可复用，前端可以支持宏/方言/复杂表面语法；代价：表面语言尚无形式语义，前端 bug 会"验证另一个程序"（已知静默错编清单），读到的源码与证明的 MIR 之间没有形式桥梁。这是整个可信链里与"代码准确性"直觉最冲突的一处，仓库也最坦率地承认它。
2. **自研完整依赖类型证明助手与 cubical 内核，而不是生成 SMT 验证条件交给外部求解器**。好处：证明是显式项、由小内核（约 1.7 万行）重检；无 mutable goal state、opaque default + controlled unfolding、声明级并行缓存使其能承受大库并服务 agent；代价：AnTT 极新、数百 wrong yes/31 次错误陈述记录、缓存是最弱环节、无统一 `Prop`/自动化弱于 Lean、经典公理相容性部分未证明。用"小内核"换"新内核风险"是 Rattle 最大的赌注。
3. **默认线性类型 + 无运行时检查 + 泛型只编译/验证一次**。好处：资源协议与 UB 类错误前移到编译期；泛型避免单态化膨胀；代价：线性/Drop/Copy 标注心智负担（Rust 方言作为减负入口）、`wrapping_*`/`MaybeNan` 逃生口需自觉、运行时类型表/类型深度带来新的 abort 面。
4. **端到端验证到 x86-64 机器码（含 x86-TSO 模型与内联汇编），而不是信任 LLVM/rustc**。好处：无 FFI 时可执行文件层面有定理；并发弱内存、优化趟、链接/运行时、`asm fn` 都在同一模型内证明；zlib/ray tracer 展示高强度验证与高性能可以兼得；代价：只支持 x86-64 Linux、trusted 面转向 MIR 语义/逻辑/定理陈述/x86-Linux 模型（模型测试而非证明）、自举链复杂且最终 `rattle` 可执行文件仍未验证、FFI 只能到 MIR、冷自举 4–6 小时。
5. **刻意不覆盖资源/时序/FFI 组合/分布式，并用 `total`/Leveled Mutex 等"更强保证伴随更强限制"的机制换取可落地的证明**。好处：保证边界清晰（不吹"绝对安全"），终止/死锁自由/功能正确性在明确假设（公平运行、无 IO、total main、调用返回假设、无线程饥饿）下证明；代价：verdict 不证明程序会取得进展（立刻栈/堆溢出满足任何契约），IO 契约是占位设计，服务器/部分代码/可 detach 线程/时序侧信道/文件内容/FFI 组合都不在强保证内；资源上界、liveness、constant-time 被列为 open questions。

---

## 4. 与传统语言的区别：为什么它能提高代码准确性

### 4.1 核心差别：从"抽样测试"到"全称证明"

传统开发（C/C++/Java/Go/Rust/动态语言）的准确性手段主要是：编译期类型检查、运行时检查（越界/溢出/空指针/异常）、测试、fuzzing、代码审查、sanitizer/静态分析。它们都非常有价值，但共同点是**抽样**或**局部规则**：测试覆盖有限输入；sanitizer 只检查实际跑到的路径；Rust 的类型系统保证内存安全与数据竞争自由，但不保证功能正确、不保证不 panic/终止、`unsafe` 代码的正确性仍靠人；C/C++ 的 UB 在编译器优化下可能让"看起来安全"的检查失效。

Rattle 的契约不是"更强的测试"或"运行时断言"，而是**对所有满足 `requires` 的输入、所有线程调度**的全称命题〔仓库 `THREAT_MODEL.md`：已验证构建对任意输入与任意线程调度无 UB〕。具体差别：

- **检查时机**：测试在运行期找反例；Rattle 在**构建期**要求为每个证明义务给出一个由内核检查的证明项。任一未闭合目标（除显式 `unproved`/`proved=False`）都会让构建失败，不生成 verdict。
- **覆盖对象**：不是"这个测试用例没崩"，而是"任意输入下都不会溢出/越界/UB，且返回值满足契约"。
- **证明的不可逃逸性**：`proofs/` 不能留洞（`?` 只用于开发时看目标）、不能自己声明公理、不能用未列出的公理；`specs/`/导出子句不能引用 `proofs/` 中的任何东西；可防止"写证明的人"作弊〔`THREAT_MODEL.md`、`THREAT_MODEL_DETAILS.md` §The adversary〕。
- **可组合性**：验证按函数/契约组合，调用者只看契约、不看被调函数体（"A proof sees its callees' contracts and never their bodies"）〔`logic/README.md`〕；因此大程序可以分解证明，而不需要一次性理解全部代码。
- **证明生成器与借用检查器不被信任**：编译器自动生成的证明/借用分割只是候选，最终必须过 AnTT 内核；这避免"验证器本身有 bug 就静默接受"的问题〔`THREAT_MODEL.md`、`overview.md`〕。

### 4.2 "准确性"的层次表：每层 Rattle 给什么、代价是什么、边界在哪

> 这张表建议直接放进视频/PPT。关键信息是：**Rattle 的保证是分层的、有条件的，不是一句"证明了就绝对正确"。**

| 层次 | Rattle 提供的机制 | 主要要求/代价 | 边界/例外 |
|---|---|---|---|
| 内存安全（Rust 式） | 所有权/借用（Polonius）、线性/Drop/Copy、`Send`/`Sync` 目标、标准库契约、分离逻辑证明（含 unsafe）、`impl Owns`/Allocator 释放权 | 需理解借用/线性；unsafe 与部分库要手写证明；泛型要 bounds；`Drop` 标注多 | 无 FFI 的已验证程序在 MIR 层无 UB；堆错误由 `core/alloc/heap/global/std` 契约排除；`proved=False`/`unproved` 不保证；FFI 只到 MIR |
| 无未定义行为（整数/指针/并发语义） | 运算符无运行时检查但生成证明义务；分离逻辑；release/acquire 弱内存逻辑；x86-TSO 后端证明 | 每个运算/索引/转换/NaN 要有证明或逃生口；并发需满足逻辑协议 | 栈/堆/线程/类型表/类型溢出允许 abort；模型漏掉的罕见执行不保证；`SeqCst` 不证 SC；FFI 假公理毁掉全部 |
| 无 panic（panic-free） | `#[never_panics]`、`#[total]`、`panics_only_if`、`total_if`；`lock()`/`join()` 无需 `unwrap()`；panic 直接 abort 不 unwind | 每条可能 panic 的路径（除法、索引、显式 panic、unwrap、库函数）都要证明不触发；泛型需 bound 方法带标记；`main` 打印要 `#[unconfined]` 就不能 total | 资源耗尽仍可 abort（栈 `SIGTRAP`、堆/表/类型溢出）；panic 打印的写入不在 claim；`#[total] async fn` 只保证每次 poll 返回 |
| 终止 | `#[total]`/`total_if` + 循环变体 measure / 递归 size + 公平性与调用返回假设 | 需要 measure、变体、引理、不变量；total 不做 IO、不能读写；`main` 必须 total；泛型方法也需标记 | 只对公平运行；假设 setback 有限；读输入需有限；系统调用、`Duration::MAX`、普通 Mutex/Condvar 唤醒、可 detach 线程、partial 服务器、`async` 完成均不保证 |
| 功能正确性（契约/规格） | `requires`/`ensures`、命名子句、ghost 参数、类型不变量+Model、`Seen`/`Slot`、trait laws、named impls、IO 契约、`asm fn` 契约、引理/tactics | 写规格+不变量+引理+证明；默认 tactic 只覆盖常见片段，归纳/难题手写；大函数可能超 50M 步限制；库多数方法无功能契约；规格需人工审阅；模式/位置等陷阱 | 规格可能弱/误导；twin 与参考实现的一致性本身由证明保证但 twin 是人工写；IO 契约只近似系统调用，不是文件内容/时序；`proved` 模块/库不完整 |
| 端到端到机器码（MIR→x86 可执行文件） | MIR 形式语义 + 契约提升；`IsBuiltFrom`/refinement 证明；后端各趟+链接+运行时+ABI 表；x86-TSO/顺序推理；x86/Linux 模型；`asm fn` 机器码证明；`Ready`/`Prints` 环境假设 | 仅 x86-64 Linux；无 FFI/image 的定理最完整；需信任 MIR 语义/逻辑/定理陈述/模型/驱动/构建；自举链与最终 `rattle` 可执行文件未验证；编译/自举成本高 | 定理假设 MIR 不 fault/类型良构；允许任意调用栈溢出与 type/table 溢出；`asm fn` NaN bits 假设；FFI 只到 MIR；模型漏掉罕见执行；机器/内核假设不运行时检查 |
| 多线程/弱内存正确性 | 借用 `&mut` 互斥 + `Send`/`Sync` 目标；分离逻辑 + RustBelt 弱内存（release/acquire、线程所见、account/欠账）；Leveled Mutex 死锁自由；spawn/join 份额；部分 wait/wake/condvar/channel 定理；`history_row` | 需层级证明、`Send`/`Sync` 目标、公平性/欠账不变式；total main 才能证死锁自由；锁需按序/有级别；future 的 Send 需检查跨 await 值 | 公平运行；`main` 非 total 或可 detach 时线程返回不保证；普通 Mutex/Condvar 丢唤醒可挂起；服务器/部分循环不保证；无 lock coupling 级别；`SeqCst` 不证 SC；future 不保证 ready；waker 共享 bound |
| 时间/内存上界、侧信道、IO 内容、FFI 组合、分布式 | 仅部分 IO 契约/`Allows` effect limit（可限制 heap abort、系统调用、映射、spawn、wait/wake 等）；其余无 | 不用于证明这些性质 | 明确不声称：时间/内存用量/侧信道；资源耗尽；旧内存内容保密；文件最终内容；FFI/C 组合定理；kernel/驱动目标；多目标/多 OS；大规模分布式定理（README Open questions） |

### 4.3 这些 bug 如何被挡住（具体场景）

| 常见 bug 类别 | 传统语言里 | Rattle 里如何被挡住 | 例子/边界 |
|---|---|---|---|
| 整数溢出/下溢/回绕 | C/C++ 有符号溢出 UB、无符号静默回绕；Rust release 回绕、debug panic | `+ - * / % << >>` 变成证明义务；要回绕必须显式 `wrapping_*` | `mod_rm` 的 `requires { reg < 8 × rm < 8 }` 证明 `0xC0 + 8*reg + rm` 不溢出；`count_above` 用不变量证 `count` 不溢出 |
| 数组越界 | C/C++ UB；Rust/Java/Go 运行时检查（panic/异常） | 索引/切片生成证明义务；证明后可去掉运行时检查 | `Vec::at` 的 `requires { index < length self.now }` + unsafe 指针 |
| use-after-free / double free / 数据竞争 | C/C++ 常见；Rust safe 子集排除，但 unsafe/FFI 仍需人工 | 所有权/借用 + 分离逻辑 + 分配器票据/`impl Owns`；`unsafe` 也验证；`Send`/`Sync` 有证明目标 | `core` 的 `Allocator` 发放释放权，证明排除 UAF；无 FFI 已验证程序无 UB |
| 功能逻辑错误（返回值不对） | 测试/断言抽查 | `ensures` 全称证明；zlib 的 `compress`/`decompress` 契约；exprc 的 `compile` 契约 | `max` 的 `ensures`；`zlib` 的 `decodes`/`short`/`window`；ray tracer 的 `result ∈ picture …` |
| 循环提前/延后终止、off-by-one | 测试/fuzz | 循环不变量 + measure；返回值契约 | `little_endian` 的 `loop-width`/`loop-width-measure`；`count_above` 的列表归纳 |
| 破坏类型不变量 | 靠封装与约定 | `ghost` 字段（构造/修改必须证明）+ `Model` | `Even` 的 `ghost even`；`Slot`/`Seen`；trait laws |
| 死锁/忘记释放锁 | 运行时靠工具/人工 | Leveled Mutex 按高→低加锁、guard 必须释放；`Send`/`Sync`；账户/欠账 | `tests/programs/counter` 的锁层级 proof；仅 total main 证无死锁 |
| 弱内存协议错误 | 极难测试/复现 | release/acquire 语义、线程所见断言、`history_row`；后端 x86-TSO 证明 | 但 **不证 `SeqCst` 顺序一致性**；`Relaxed` 在 Rattle 中按 acquire/release 处理 |
| 内联汇编/优化改变语义 | 依赖人工审计/测试 | `asm fn` 的机器码与 body 都对契约证明；优化/后端有 refinement 证明 | zlib AVX-512 kernel、ray tracer AVX2/AVX-512 kernel 均被证明；`asm fn` NaN bits 有处理器假设 |
| "编译器/后端把代码编错" | 信任 GCC/LLVM/rustc | 自研后端从 MIR 到可执行文件的语义保持证明（含优化与链接/运行时）；x86/Linux 模型 | **前端（源码→MIR）未证明**；最终 `rattle` 二进制未验证；模型与真实硬件一致是测试不是证明 |
| AI 生成的代码"骗过测试" | 削弱断言、硬编码、只过样例 | 规格写在契约里，构建强制证明；证明不能留洞/加公理；`skills` 明确禁止弱化契约 | 但规格本身仍可能写错/写弱；AI 也可能参与写规格与证明；仍需审阅 |

### 4.4 与 Rust 的对比

**Rust 保证什么**（背景知识）：safe Rust 通过所有权/借用/生命周期/`Send`/`Sync` 防止 use-after-free、double free、数据竞争；`unsafe` 块内由作者负责；`Result` 处理可恢复错误，panic 可 unwind；整数 overflow 在 debug panic、release 回绕；数组索引 panic；不保证功能正确、不保证终止、不保证无 panic、不保证无死锁；编译器/LLVM 可信但未证明。

**Rattle 的回应**〔仓库〕：

- **把 Rust 的运行时/潜在问题变成证明义务**：溢出、越界、除零、移位、cast、NaN 全部要证明；想回绕/NaN 必须显式。**移除了这些运行时检查**（而不是靠优化器消除），并且 unsafe 代码也验证。
- **从"内存安全"提升到"功能正确"**：`requires`/`ensures`、类型不变量、trait laws、IO 契约、`asm fn` 契约、自研验证后端，使"返回什么值、做什么系统调用、是否终止"都能成为定理。
- **并发与异步**：Leveled Mutex 死锁自由（有限条件下）、强化的弱内存模型、`Send`/`Sync` 证明目标、`async` 取消契约、`Pin` 语言化。
- **线性类型默认**：Rust 默认仿射（可泄漏），Rattle 默认线性（必须恰好消费一次），适合表达"必须关闭/必须释放/必须使用"的资源协议。
- **更小的信任链（在无 FFI 时）**：不信任 LLVM/rustc 生成正确代码，而是证明自己的后端保持 MIR 语义；但这被新的信任链替代（AnTT/前端/MIR 语义/模型/驱动/构建），且 AnTT 很新。

**Rattle 相对 Rust 的现实差距**〔`GUIDE.md`、`REFERENCE.md` §What is missing〕：没有包管理器/crates.io、没有过程宏/build.rs、`static mut`/`union`/`repr(packed)`/`repr(C)` 枚举等缺失、标准库较薄、只支持 x86-64 Linux、无完整调试信息、没有 Rattle 官方 LSP/IDE 插件（文档仅见 AnTT LSP 与语法高亮）、证明编写门槛高、Rust 方言有 lookup/derive/edition 等已知 gotcha（见 `tests/dialect/README.md`）。**两者不是替代关系：Rattle 更像"Rust 生态的长期研究分支/验证实验平台"**〔分析〕。

### 4.5 与其他验证路线对比（大表）

> 下表 Rattle/AnTT 事实来自仓库文档；其他系统是通用领域知识概括〔分析〕，版本差异大，仅用于定位，不是精确排名或评测。

| 系统/方法 | 语法基础 | 验证对象/规格语言 | 何时检查 | 全称性 | 功能正确性 | 到机器码/后端 | 可信基/主要限制 | 生态/成熟度 |
|---|---|---|---|---|---|---|---|---|
| **Rattle（plain，无 FFI）** | Rust 风格 + 线性类型 + 契约 | AnTT（依赖类型/cubical/HIT） | 编译期 | 任意输入、任意线程调度（公平/假设下） | 是（需契约证明） | **是**：MIR→x86-64 Linux 可执行文件有证明；前端与 `rattle` 二进制未验证；模型测试非证明 | AnTT/前端/MIR 语义/逻辑定义/模型/驱动/构建 | research preview；仅 x86-64 Linux；不维护；无包管理 |
| **Rattle（Rust dialect）** | Rust 子集/方言 | 可逐步加契约（`.rt`） | 编译期 | 安全部分对任意输入/调度 | 默认否（可加契约） | 同上（同一 crate 契约） | 同上 | 适合渐进采用起点 |
| **Rust** | Rust | 无内建功能规格；可外接工具 | 编译期 | safe 子集（依赖 rustc 正确性） | 否 | 是（rustc/LLVM，未证明） | rustc/LLVM/标准库/unsafe 作者 | 巨大成熟生态 |
| **C/C++** | C/C++ | 无 | 编译期+运行期 UB | 否 | 否 | 是（GCC/Clang 未证明） | 编译器、程序员、UB 假设 | 巨大 |
| **Java/C#/动态语言** | 各自 | 运行时类型/GC/断言/库 | 运行期 | 抽样 | 否 | JIT/解释器 | 运行时/GC/JIT/标准库 | 巨大 |
| **Eiffel / DbC** | Eiffel | 运行时前置/后置/不变量 | 运行期（可关） | 否 | 断言检查 | 常规编译器 | 断言开关/编译器 | 小众 |
| **Dafny** | Dafny 命令式/OO | 契约/ghost/循环不变式；Boogie+Z3 | 编译期 | 对规格、依赖 SMT/翻译 | 是 | 编译到 C#/Java/Go/C++ 等；未验证后端 | Dafny/Boogie/Z3 | 工业/教学（AWS 等） |
| **SPARK/Ada** | Ada 子集 | 契约/不变量；GNATprove→Why3/SMT | 编译期 | 对规格 | 是 | 到原生 Ada；GNAT/证明器未端到端证明 | GNATprove/Why3/SMT/Ada 编译器 | 安全关键工业成熟 |
| **Why3** | WhyML | 规范 + VC 生成 + 多证明器 | 编译期 | 对规格 | 是 | 不直接出可执行（供其他工具） | VC 生成器/证明器 | 验证平台 |
| **Verus** | Rust 子集 | Rust 内 spec/proof（线性 ghost）+ Z3 | 编译期 | 依赖 SMT | 是 | 到 rustc/LLVM；无端到端机器码定理 | rustc/LLVM/Verus/Z3 | 研究/工业增长，自动化好 |
| **Creusot** | Rust（MIR→Coma） | WhyML/Why3 | 编译期 | 依赖 Why3/求解器 | 是 | 到 rustc/LLVM；未验证 | Why3/外部证明器/翻译 | 研究工具 |
| **Prusti** | Rust | 注解→Viper | 编译期 | 依赖 Viper/Z3 | 是（安全片段） | 到 rustc/LLVM；未验证 | Viper/Z3/编码 | 研究工具 |
| **Kani** | Rust | 断言/harness；CBMC | 编译期 | **有界模型检验**（非无界证明） | 找反例/有界断言 | 到 MIR/LLVM；未验证 | CBMC/编码 | 工业（AWS）用于查 bug |
| **F*/Low*** | F*（ML 风格）+ Low* C 子集 | 依赖/细化/效果 + SMT | 编译期 | 对规格 | 是 | 提取到 C（KreMLin 有验证，非到机器码字节） | F*/SMT/Z3/C 编译器 | 密码学/协议真实部署（HACL*/EverCrypt） |
| **ATS** | ATS（ML/C 混合） | 依赖/线性类型 + 定理证明约束 | 编译期 | 对规格 | 是（需证明） | 编译到 C；后端未证明 | ATS 类型检查器/运行时/C | 小众研究，学习曲线陡 |
| **Coq/Lean/Agda** | 依赖类型函数式/证明语言 | 各自逻辑/内核 | 检查期 | 对形式化陈述 | 对形式化陈述 | 无内建到 x86 机器码的完整系统验证管线（可抽取到高级语言） | 各自内核（Lean 有外部验证器） | 数学形式化/PL 研究生态 |
| **AnTT（单独）** | Agda 风格依赖类型/cubical | 自身 | 检查期 | 对形式化陈述 | 对陈述 | 无程序后端，被 Rattle 使用 | 主内核/elaborator/缓存；慢内核定理未公开 | 3 个月新项目 |
| **CompCert** | C（Clight） | 无规格语言（编译器正确性） | 编译期 | 语义保持 | 不验证源程序规格 | 到汇编（假设汇编/链接/OS） | 汇编器/链接器/OS/Coq | 工业/研究采用 |
| **CakeML** | ML | HOL4 规范 | 编译期 | 验证编译器/运行时到 x86-64 | 程序性质需另证 | 到 x86-64 机器码 | HOL4/硬件/OS 假设 | 研究标杆 |
| **seL4 / CertiKOS** | C / 特定内核语言 | Isabelle/HOL 或 Coq 规范 | 证明期 | 精化到 C | 是（内核） | 到 C（信任编译器/汇编/硬件） | 编译器/汇编/硬件/启动代码 | 特定内核，成本极高 |
| **Bedrock2 / Vale** | Coq DSL / 汇编 DSL | Coq / SMT | 证明期 | 对规格 | 是 | 到 RISC-V/汇编（经验证编译器） | Coq/SMT/汇编器 | 研究，领域专用 |

### 4.6 为什么"证明过了"仍然可能出错（必须讲清的边界）

这是本报告最重要的诚实章节；视频里也建议保留，否则容易变成营销：

1. **规格错了/弱了**：验证器只保证"程序满足写下来的契约"，不保证"契约表达了你的真实意图"。
   - 仓库列出许多**不会警告的误导性写法**（`THREAT_MODEL_DETAILS.md` §Contracts that mislead）：模式里 `Some LIMIT` 会绑定变量匹配任意 `Some`（要写 `Some types.LIMIT`）；带后缀/引号的字面量、未导入构造器也会绑变量；无空格运算符（`x∷[]`）是一个变量；`--` 是 AnTT 注释、`^` 是幂、`-` 截断到 0、除零给 0；`types.LIMIT` 引用代码里的常量，改常量就改了引用它的 claim；`Cell`/`RefCell`/原子/锁内部内容对契约不可见；`&mut .new` 在前提/不变量里可让契约变空（编译器拒绝许多但不全部）；存在量词忽略结构体不变量；specs 字段/参数按位置，重排会改含义；哈希相关声明必须点出可能碰撞的两个输入。
   - 外部公开文章《Three bugs in Anthropic's verified Rattle parser》（Modestas Valauskas, 2026-12-19）给出了三个语法解析边界 bug，并指出一个经典观点：**形式化验证可以证明"实现符合规范"，不能证明"规范符合作者意图"**〔公开；该文把问题类比为"数学家抓狮子"；仓库自身也把前端列为 trusted 并承认已知 bug，所以这类 bug 并不违背仓库的威胁模型〕。
   - 正确用法：**必须人工审阅契约和 `specs/`**；对重要程序，故意破坏函数体/契约看构建是否拒绝（`skills/rattle/SKILL.md` 的"contract can be too weak and still prove"提醒）。
2. **资源耗尽未被排除**：栈溢出、堆耗尽、线程创建失败、类型表空间耗尽、泛型类型过大/过深/自包含都会 abort；后端定理允许任意调用处栈溢出——**"立刻栈溢出"的程序满足任何契约**，甚至 `#[total]`。文档给出的反例：
   ```rattle
   // 立刻 OOM，满足任何 ensures（甚至 #[total]）
   let mut all = std::vec::from_elem(0u8, !0);
   all.push(0);
   let _count = all.len();
   0
   ```
   〔`THREAT_MODEL_DETAILS.md` 开头〕因此"verdict 通过"不等于"程序会取得进展"；必须实际运行并检查资源上界（后者目前不能写进契约）。
3. **FFI 公理**：外来函数的契约作为公理；**一条假公理可以让整个证明（包括内存安全）失效**；带 FFI 的程序只验证到 MIR，还要额外信任后端处理、链接器、libc、hosted runtime、第二次链接等。由外部代码调用的程序需要 `proved=False`（没有任何保证）〔`THREAT_MODEL.md` §With foreign code〕。
4. **可信基本身可能有 bug**：
   - **AnTT**：三个月大的项目；主内核/elaborator/tactic 只有数天到数周攻击历史；作者自述自 2026-08-31 以来公开记录 591 个 wrong yes（下界）、31 次错误陈述被接受、8 个 open；主内核曾被发现 4 个 `⊥` 证明（已修复）；缓存是"最弱部分"，超过一半的已知错误接受与缓存有关；慢内核的 Lean 元定理未发表且不覆盖主内核；对 LEM/choice 的相容性是"预期但未证明"〔`antt/docs/overview.md`、`THREAT_MODEL_DETAILS.md`〕。注意这些数字包含"攻击者构造的恶意文本/历史版本"，不等于普通源码每天被骗过；但确实说明系统很新。
   - **前端未证明**：源码到 MIR 的 lowering 是 best effort，已有独立对比与 AI 审计；审计发现约 40 个前端 bug（有静默错编/误接受）、约 10 个 FFI bug、十余种契约误导；有些仍未公开列出〔`THREAT_MODEL_DETAILS.md` §How it has been tested〕。**验证的是 MIR，不是你读的源码。**
   - **x86/Linux 模型**：模型与真实系统一致是**测试而非证明**；模型已知漏掉某些罕见执行；大量环境假设（无 debugger、无 `/proc` 改写、fd 0-2 打开、无 seccomp 阻拦、只收特定信号、无 SEV/TDX/FRED/PT 等）不运行时检查〔`THREAT_MODEL.md` §The machine〕。
   - **构建**：Bazel、规则、缓存、SHA-256 都在可信基；伪造/过期缓存、构建期间保存文件可能得到旧文本的 verdict；不要共享不可信缓存，不要在验证长任务运行时改源码〔`THREAT_MODEL_DETAILS.md` §The adversary〕。
5. **时序/侧信道/时间/内存上界/文件最终内容/分布式**：明确不声称〔`THREAT_MODEL_DETAILS.md` §What isn't claimed、`README.md` Open questions〕。
6. **未证明构建**：`--unproved`、`proved=False`、`unproved` 模块——没有任何保证，连安全代码都可能内存损坏；不能依赖已验证 crate 依赖它们〔`REFERENCE.md`〕。
7. **研究预览声明**：不维护、不接受贡献、未安全审计、不得用于部署或验证不可信/恶意代码；不共享 AnTT/Bazel 缓存；工具/测试脚本只适合可信输入〔`README.md` §Security considerations〕。

### 4.7 对 AI 时代软件工程的意义〔仓库立场 + 分析〕

- **验收标准的改变**：当 LLM 几分钟写几千行代码，"测试全绿"很容易被"写死边界/削弱断言/过拟合样例"骗过；形式化契约 + 内核检查提供了一个非黑即白、难以作弊的验收标准（前提仍是规格正确）。仓库 `skills/rattle/SKILL.md` 把"禁止靠改弱契约通过"写进 agent 工作流，正是这个思路。
- **人机分工的改变**：人负责写/审规格与关键证明、审计可信基；AI 负责补证明、改不变量、做大规模机械工作。Mathlib 翻译与 GRH 证明翻译展示"agent 写证明 + 内核检查"的规模潜力，但 GRH 证明未经同行评审，AnTT 本身也由 AI 大量参与开发/审计，仍需人类问责。
- **对 RL/训练的意义**：可复现的"编译通过/拒绝"是天然的可验证奖励信号；但奖励若只以"编译通过"为目标，也可能催生"弱化契约"之类作弊，需要独立的规格审查/测试集/慢内核重查。
- **验证经济学**：验证器便宜、规格与证明贵；维护证明的成本、可信基规模、工具链与人的培训都是采用门槛。Rattle 的"线性类型 + 契约 + 依赖类型证明 + 验证后端"组合适合**高价值、低变化、可形式化的模块**（密码学、内核组件、分配器、编译器、协议），而不是所有业务代码。

---

## 5. 设计灵感与历史谱系

> 本章回答用户的第四、五个问题：**它的设计灵感来自哪里？以前有没有这种语言？为什么以前没有/没有流行？为什么是现在？** 仓库的 `README.md` Acknowledgments 与 `RELATED_WORK.md` 给出了非常完整、逐目录的影响清单；`antt/docs/sources.md` 给出了 AnTT 读过的文献。以下§5.1 严格按仓库自述整理；§5.2–5.5 是公认 PL/形式化方法史实与本报告分析，非仓库主张。

### 5.1 直接继承：Rattle/AnTT 站在谁的肩膀上〔仓库〕

| 来源 | 具体贡献（Rattle/AnTT 用了什么） |
|---|---|
| **Rust** | 语法、类型系统、MIR、标准库分层、所有权/借用/`Send`/`Sync`、`unsafe` 模型；借用检查器跟随 **Polonius**；MIR 来自 Rust RFC 1211（places/显式 drop/drop flags）与 RFC 320、RFC 2025（two-phase borrow）、RFC 2094（NLL）、RFC 3514（浮点语义）、`std::simd`；pinning 来自 withoutboats 的 *Pinned Places*（2024）；rustc 的 `IndexVec`/`DefPathHash`、rust-analyzer 的 spans/typed views、red-green 增量算法、macro matcher；标准库实现参考 Rust 与 Go/Abseil/Folly/CPython/PostgreSQL 等 |
| **RustBelt 系程序逻辑** | **Iris**（resource algebras、invariants、ghost updates、证明模式）；**RustBelt**（lifetime logic、ownership/sharing、delayed sharing）；**RustBelt Meets Relaxed Memory**（view-dependent assertions、acquire/release 作为 message/view）；**RustHornBelt**（观察引用最后值生成契约）；**RefinedRust**（PLDI 2024 + OOPSLA 2026 follow-up；`&mut` 的 ghost names）；**Nola**（PLDI 2025；无 later modality 的借用/不变量）；RSL、TaDA（原子不变量/逻辑原子性）、Certified Assembly Programming（存储的规范/代码指针）、VIP（C 整数-指针转换/provenance） |
| **MIR 语义与解释器** | **MiniRust**（目标参数、abstract bytes、指针=地址+provenance）；**Miri**（POPL 2026；UB 检测解释器、向量时钟、SplitMix64）；**Interaction Trees**（调用是开放操作、递归由 handler 处理）；**Choice Trees**（非确定性选择为节点）；**WebAssembly**（blocks/loops/exit by depth）；**IEEE 754** 浮点与 NaN bits；**Rust `std::simd`** |
| **终止与死锁自由** | Deadlock-Free Channels and Locks（Leino 等，ESOP 2010；带 level 的义务）；Modular Termination Verification（Jacobs 等，ECOOP 2015；跨模块/回调 measure）；Ghost Signals（Reinhard & Jacobs，CAV 2021；公平调度下忙等终止）；Deadlock-Free Monitors（ESOP 2018）；Hemlock/Fissile Locks（分配器/OS 锁） |
| **验证编译** | **CompCert**（Leroy，CACM 2009；simulation/语义保持/内存关系）；**Concurrent CompCert**；**Cho et al. PLDI 2022**（弱内存下优化编译的顺序推理）；**x86-TSO**（Sewell 等，CACM 2010；每线程 store buffer）；Lahav 等（弱内存公平性）；Jones（TOPLAS 1983；rely/guarantee）；Rideau & Leroy（CC 2010；寄存器分配/溢出校验） |
| **编译器与运行时** | **Swift**（泛型一次编译+可选特化；witness tables/运行时类型元数据）；**LLVM**（许多优化趟/阈值/浮点 lowering/ABI 思路）；**Zig**（data-oriented 编译器设计：扁平表+类型化索引）；**Mimalloc**（Leijen 等，APLAS 2019）与 **StarMalloc**（OOPSLA 2024；分配器契约）；NPTL、Hemlock/Fissile Locks、Hoard（每线程 heap）；Build Systems à la Carte（ICFP 2018）、red-green 算法、Bazel Skyframe（编译器增量/并行引擎）；EverParse（编码器/解码器对同一参考 parser 证明）；SipHash/xxHash/FNV；Pratt 解析/Cichelli 完美哈希 |
| **类型论与 AnTT** | **Cartesian cubical type theory**（Angiuli 等，MSCS 2021）；**Higher inductive types**（Cavallo & Harper，POPL 2019）；**Agda / Cubical Agda / cooltt / redtt / cctt / smalltt / elaboration-zoo**（最直接启发）；Cockx（依赖模式匹配/deep clauses）；Bidirectional Elaborators à la Carte（2026）；**Controlled unfolding**（Gratzer 等，2025/2026）；**Lean/Mathlib**（库设计与 Mathlib 翻译）；Containers（严格正类型）；M-types（非良基树/coinduction 的替代）；Aeneas/Charon/Lean（慢内核规则验证，未发表证明）；Abel–Coquand / Gilbert 等（proof irrelevance 思想，AnTT 用空类型 η/无索引数据定义相等来近似） |
| **处理器与内存建模** | Intel/AMD 手册（解码/编码/指令语义/内存序/分页/中断/VM）；**Stratified Synthesis**（Heule 等，PLDI 2016；用实验数据校准指令语义）；**x86-TSO**；Lean 4；可执行 x86/Linux 模型（能启动 Linux、运行 GCC/Python/Java/nginx/Doom/Lean） |

> 想自己顺着读：`research/RELATED_WORK.md` 按编译器/逻辑/库目录逐条列出了论文与"我们取了哪个想法"；`research/antt-docs/sources.md` 列了 AnTT 读过的实现与文献。**这是仓库最值得读的两份文件**，比任何二手解读都准确。

### 5.2 历史先驱：60 年的"提高代码正确性"路线

> 下面是公认的 PL/形式化方法史实（年代为近似，具体年份以论文/项目页为准）。Rattle 的每个零件几乎都能在历史上找到源头，但没有一个前辈把全部零件装成同一辆车。

| 年代 | 路线/系统 | 核心思想 | 主要贡献 | 根本局限（为什么没成为通用主流语言） |
|---|---|---|---|---|
| 1949–1969 | Turing、Floyd、Hoare、Dijkstra | 用断言/前置后置条件证明程序正确；Hoare 逻辑 `{P} S {Q}`；最弱前置条件 | 程序验证的数学基础；契约式语言的思想祖先 | 手工证明/不变量；指针、别名、并发、规模未解决；无自动化/工具链 |
| 1960s–1980s | 指称语义、VDM、Z、B、LCF/ML/HOL/Isabelle | 用数学对象定义语言语义；精化方法；可编程证明器/tactic | 形式语义与证明助手传统；工业安全关键规范（B 在铁路） | 规范与代码分离；工具/证明门槛高；非通用编程语言；生态弱 |
| 1973–1990s | ML/Standard ML/OCaml/Haskell | Hindley–Milner 类型推断、代数数据类型、模块、GC、类型类/Monad | 类型安全与模块化；证明助手的元语言；高阶类型编程 | 类型≠功能正确；GC/性能/惰性难预测；无低层内存/并发验证 |
| 1980s–2000s | AUTOMATH、Martin-Löf、Nuprl、Coq、Agda、Cayenne、Epigram、Idris、Lean | 依赖类型、命题=类型、证明项/内核、HIT/cubical、univalence | 数学形式化（四色定理、Mathlib、GRH）；tactic/elaborator；可抽取程序 | 主要是证明助手/函数式语言，非系统语言；无所有权/借用/弱内存/OS 模型；Cayenne 因一般递归破坏一致性；提取/性能/生态有限 |
| 1990s–2000s | 线性类型、region types、Cyclone | 资源使用受控、别名/区域管理 | Rust 所有权/借用检查的直接先声 | 研究原型/工具不成熟；表达力与易用性权衡；未形成生态 |
| 1986–2010s | Eiffel（DbC）、JML/ESC-Java、Spec#、Boogie、Frama-C、Dafny、SPARK/Ada、Why3 | 契约/不变量/循环不变式/终止度量 + 静态检查/VC/SMT | 契约式设计影响深远；Dafny/SPARK 在工业/教育使用；Why3 成验证平台 | Eiffel 主要是运行时检查；Dafny/SPARK 依赖 SMT/编译链未证明；非通用低层系统语言/弱内存逻辑；证明工程成本高 |
| 2001–现在 | 分离逻辑、并发分离逻辑、Iris/RustBelt/RefinedRust/Nola | 指针/堆局部推理、ghost state、不变量、弱内存、Rust 类型系统语义健全性 | 让"Rust 式所有权+unsafe+并发"可以形式化验证；Rattle 逻辑的直接基础 | 高阶逻辑专家门槛；证明工程重；主要停留在元层/研究原型；需与编译器/库集成 |
| 2005–2017 | ATS、F*/Low*/HACL*/EverCrypt、Vale | 依赖/线性/细化类型 + 低层编程；Low* C 子集；验证过的密码学汇编 | 真实部署的经过验证的高性能密码代码；证明低层内存安全与功能正确 | ATS 学习曲线/社区小；F*/Low* 提取到 C、依赖 SMT/外部编译器、非端到端机器码、无 Rust 式所有权/弱内存；Vale 领域专用 |
| 2009–2022 | CompCert、seL4、CertiKOS、CakeML、Bedrock2 | 验证编译器语义保持、验证 OS 内核、验证编译器/运行时到机器码 | 端到端验证的标杆；证明"机器码级正确性"工程可行 | 分别针对 C 编译器/特定内核/ML/Coq DSL；不是"通用系统语言+内置依赖契约"；编译器/汇编/硬件假设；成本高 |
| 2010–现在 | Rust、Polonius、Miri、MiniRust、Verus、Creusot、Prusti、Kani | 所有权/借用工业化；Rust 程序逻辑/验证工具；UB 检测；有界模型检验 | Rust 生态与验证工具链；MIR/借用检查器/解释器成为公共基础设施 | Rust 本身无功能正确性证明；验证工具分散、多依赖 SMT/未验证编译链、只到中间表示/源码级、不是语言内建端到端 |
| 2013–2021 | Lean 4、Mathlib、Coq、Agda 生态 | 依赖类型/证明助手工程化与大规模数学库 | 大规模形式化经验；AI 辅助证明的试验场 | 非系统语言；无 Rust 式所有权/系统验证后端；各自内核/工具链信任问题 |
| 2026 | **Rattle + AnTT + x86-model** | 把上述路线集成到"Rust 风格系统语言 + 契约 + 依赖类型证明助手 + 程序逻辑 + 验证后端 + 可执行机器模型 + 自举 + 面向 agent" | 公开的完整组合与示例；从规格到 x86 模型/字节的定理链 | research preview；前端未证明、AnTT 很新、模型测试非证明、只支持 x86-64 Linux、生态缺失、性能数据 preliminary |

### 5.3 直接回答："以前有没有这种类型的编程语言？"

**思想上前驱很多，工程组合上没有完全相同的公开系统。**

- 如果你说的"这种类型"是**用类型/逻辑保证正确性的语言**：有，非常多——依赖类型语言（Agda/Coq/Lean/Idris、ATS、F*）、契约验证语言（Dafny/SPARK/Why3）、细化类型（Liquid Haskell/RefinedRust/Flux）、带证明的低层语言（Bedrock2/Vale/Low*）、以及验证工具（Verus/Creusot/Prusti/Kani）。[Rattle 的作者自己也不声称发明了这些思想；Acknowledgments 列了几十项前人工作。]
- 如果你说的是**"Rust 式通用系统语言 + 依赖类型证明助手 + RustBelt 系程序逻辑 + 有语义的 MIR + 到机器码的验证后端 + 可执行 x86/Linux 模型 + 自举 + 面向 AI agent"**这个完整组合：截至本报告检索，未发现此前有完全相同的公开系统。最接近的几类：

  | 最接近者 | 与 Rattle 共享 | 关键差异（相对 Rattle 的完整主张） |
  |---|---|---|
  | **Verus**（Rust 子集 + Z3） | Rust 语法/所有权、契约/证明、可验证系统代码、自动化好 | 用 SMT 不是依赖类型证明助手；主要覆盖安全 Rust 子集；只到 MIR/rustc/LLVM，无端到端机器码定理；无 x86/Linux 模型；非自举 |
  | **Creusot / Prusti** | Rust → 中间验证层 → 外部证明器 | 依赖 Why3/Viper/Z3；覆盖/自动化有限；无端到端机器码；不是新语言/新证明助手 |
  | **F* + Low*** | 依赖/细化类型 + 低层 C 子集 + 高性能已验证密码 | 提取到 C（外部编译器）；SMT 自动化；无 Rust 式所有权/借用/弱内存/系统本体；无 x86/Linux 模型与端到端字节定理 |
  | **ATS** | 依赖/线性类型 + 定理证明 + C 后端 + 无 GC | 语法/门槛/社区；无验证后端与机器模型；无 Rust 式借用/并发逻辑；非 agent 设计 |
  | **Dafny / SPARK / Why3** | 契约、ghost、循环不变式、终止度量、SMT 自动化 | 目标语言/运行时不同（Dafny 编译到高级语言，SPARK 是 Ada 子集）；非低层通用系统语言；无完整依赖类型/弱内存逻辑；无端到端机器码定理 |
  | **CompCert / CakeML / seL4 / CertiKOS / Bedrock2** | 端到端验证或机器码级证明 | 特定编译器/内核/ML/Coq DSL；不是"带内置契约的通用系统编程语言"；证明成本/生态 |
  | **Rust + RustBelt/Miri/Polonius/RefinedRust/Kani/Verus** | 全部零件分散存在，Rust 是公共底座 | 不是单一语言内建契约与统一证明链；多数工具只到 MIR/模型/有界检验 |
  | **Lean/Coq/Agda + 抽取** | 依赖类型证明与大规模库 | 不是系统编程语言；抽取/编译器链未提供到字节的验证保证 |

一句话：**Rattle 更像一次"系统集成式创新"（把 2018–2026 年间才成熟的 RustBelt 系逻辑、可执行 x86 模型、可扩展依赖类型证明助手与 AI 证明代理装进同一个开源栈），而不是从零发明了某个单一理论。**

### 5.4 为什么这种语言以前没有被发明/没有流行？

#### 技术原因

1. **Rust 式所有权 + 借用 + 并发/弱内存的程序逻辑直到 2018–2026 才成熟。** 分离逻辑（2001/2002）解决了指针/堆局部推理，但"所有权+生命周期+借用+内部可变性+并发+弱内存"的组合要等 RustBelt（POPL 2018）、RustBelt Meets Relaxed Memory（POPL 2020）、RustHornBelt（PLDI 2022）、RefinedRust（PLDI 2024）、Nola（PLDI 2025）。Rust 本身也 2010 年才出现、2015 年 1.0，MIR/Polonius 更晚。没有这条链，就无法为"既有 unsafe/指针/并发、又有安全抽象"的通用系统语言写出可伸缩的契约逻辑。
2. **依赖类型证明助手的规模、缓存、可预测性与自动化不够。** 历史上 Coq/Agda/Lean/Isabelle 在大型证明上受 elaborator 复杂、type class/instance 搜索不可预测、tactic 脚本状态机、缺少细粒度缓存/并行、opaque/reducibility 机制 ad hoc、检查慢等困扰。AnTT 的声明级并行/缓存、early cutoff、opaque default + controlled unfolding、无 mutable goal state、tactic 作为项、可预测求解、Native 扩展，都是针对这些工程痛点；但代价是 `Prop`/自动化/归纳等限制与新的实现风险。没有这些工程突破，依赖类型只能停留在"数学证明助手/研究语言"。
3. **验证编译到真实 x86 弱内存 Linux 的机器模型出现得晚。** CompCert（2009）是单线程、无弱内存的 C 编译；并发编译（Concurrent CompCert 2020）、弱内存优化编译（Cho et al. 2022）、x86-TSO（2010）才逐步到位；完整可执行、能启动 Linux 并运行真实应用的 x86 模型（x86-model）是巨大工程，依赖 Lean 4/自动化，且与真实硬件一致仍是测试而非证明。没有这个模型，就无法把通用系统程序正确性"闭合到执行字节"。
4. **自动化不足。** SMT（Z3 等）能自动验证 Dafny/SPARK/Why3/Verus/Creusot 风格属性，但受触发器/量词/非线性/高阶/并发/递归定义限制；foundational 证明（Iris/RustBelt）自动化更差。Kani 的有界模型检验只能找反例/有界断言。Rattle 也仍以手写证明为主（"Most proofs are by hand"），需要大量迭代；没有 AI 证明代理前，通用系统语言的证明工程成本高到不可行。
5. **性能与编译时间。** 历史上验证系统常以性能/编译器复杂度换证明，或只做领域专用。Rattle 试图同时做到 10× debug 编译、<100ms 增量、O3 与 LLVM O3 竞争、zlib/ray tracer 级性能，这需要自研优化后端 + 全部优化/后端证明 + 编译工程；当前冷自举仍要 4–6 小时、全量测试数小时，性能/编译成本仍是采用门槛。
6. **前端可信问题与语言复杂度。** 现代语言前端（解析、宏、名字解析、类型推断、trait 求解、coercion、drop/borrow、MIR lowering、cfg/edition、契约解释）极复杂；Rattle 明确说表面语言无形式语义、前端被信任、已知静默错编与契约歧义。历史上 CompCert 只证明后端，前端也常是信任；Rattle 把它显式暴露出来，是诚实但未解决的开放问题。
7. **证明助手/内核/缓存本身的可信度。** Coq/Isabelle/HOL/Lean/Agda 都出过 soundness bug；Rattle 的 AnTT 只有三个月大、两套内核、591 wrong yes/31 false accepted/8 open、缓存最弱、慢内核证明未公开、LEM/choice 相容性未证明。历史上要让人敢把"安全关键"押在新内核上，需要长期社区审计与独立重查——目前 AnTT 还没有。
8. **理论整合难度**：把依赖类型（cubical/HIT）、子结构/借用逻辑、弱内存、浮点/实数与舍入、SIMD、OS 系统调用、FFI、运行时/分配器、并发终止全部放进一个逻辑，是极大的理论/工程整合。Rattle 文档直接说"All of the logic beyond the choice tree... may still change"；`IsCorrect` 不证明进度/资源上界/IO 完整性。

#### 社会 / 经济原因

1. **证明成本高、专家稀缺**：形式化方法/证明工程需要长期训练；CompCert、seL4、CertiKOS、CakeML、F*/HACL* 等都由研究团队多年投入。工业界通常只在安全关键/高价值场景（航空、铁路、密码、内核、云隔离）投入；通用应用开发者不会为功能正确性支付高昂证明成本。
2. **缺少 AI 辅助，证明难自动化**：AI 直到 2025–2026 才展示出在 Lean/Coq/Agda 中写证明、翻译 Mathlib、攻击内核的能力；AnTT 的 230k Mathlib 翻译、GRH 1.4 GB 证明检查、每日 AI 攻击都依赖这一代模型。没有它们，"通用系统语言 + 大规模形式验证"的人力模型不成立。
3. **库、生态、包管理、FFI、工具链**：语言成功不只靠语言——需要标准库、第三方库、构建/包管理、IDE、调试、文档、社区、ABI/FFI。Rattle 目前只有 Bazel monorepo 式结构，没有 package registry；只支持 x86-64 Linux 无 glibc；语言和标准库不完整；FFI 契约是公理；没有官方 Rattle LSP/编辑器插件（AnTT 有 LSP 但无客户端）；不是 kernel target。Rust 自身也用了多年建生态，可验证语言还要额外承担库契约/证明成本。
4. **学术与工程激励不同**：学术界奖励新论文/原型/新逻辑（RefinedRust、Nola、Bedrock2、Vale 等），工业界要求可维护性、向后兼容、性能、人才供给与支持；研究原型常停在论文/实验室。Rattle 本身标为 research preview、不维护、不接受贡献，也反映这是"公开实验、收集反馈"而非产品化承诺；长期能否持续维护是开放问题。
5. **以往验证系统多为特定领域/非通用/性能妥协/专用证明语言**：seL4/CertiKOS 是特定内核；CompCert 是 C 编译器；CakeML 是 ML；Vale 是密码学汇编；Bedrock2 是 Coq DSL；Dafny/SPARK/Why3 是验证语言/Ada 子集且运行时/编译链未端到端证明；F*/Low* 专注密码学/协议提取到 C；Verus/Creusot/Prusti 只覆盖 Rust 子集且依赖外部求解器；ATS 研究性强/生态小。"通用系统语言 + 高性能 + 完整证明 + 端到端"的组合此前无人做成公开系统。
6. **技术优越不等于生态成功**〔分析〕：Rust 本身也用了多年才成为主流系统语言；可验证语言还要多一层成本。Rattle 即使技术路线成立，要流行也需解决库/生态/工具链/性能/人才/信任/多平台问题；当前显然不是成熟产品。

### 5.5 为什么是现在（2026）？

1. **AI 写证明已经可行**〔仓库展示〕：AnTT 检查近全部 Mathlib（>230k 定理，冷启动约 6 分钟/16 核，preliminary）；Lean 的 GRH 证明被翻译成 1.4 GB AnTT 项并检查（未同行评审）；仓库提供 agent skills；AnTT 明确为 agent 规模验证设计（可预测求解、holes、tactic 是项、声明级缓存/并行、opaque 默认）；AI agents 也用于审计/攻击内核、前端、trait solver（2026 年 9–10 月每日攻击，之后风险变更时攻击）。
2. **Rust 生态与 Iris 系列成熟**：Rust 成为主流系统语言，MIR/borrow checker/Polonius/Miri 等基础设施可用；Iris/RustBelt 系经 2015–2026 发展出 Rattle 程序逻辑所需的几乎全部组件。Rattle 不需要从零发明程序逻辑，而是把已发表的理论工程化进 AnTT。
3. **可执行 x86/Linux 模型成熟**：Lean 4、x86-TSO、Stratified Synthesis 式指令语义、能启动 Linux 并跑 JVM/GCC/Python/Doom/Lean 的可执行模型，使"程序正确性证到真实机器模型"从论文变成可操作对象（虽然是测试而非证明、且有大量假设）。
4. **Anthropic 的资源与愿景**：Anthropic 明确相信"当 LLM 写大多数代码时，形式验证是使软件开发正确且安全的关键技术"，愿意投入团队与大型工程（AnTT + 编译器 + 模型 + 库 + 示例）并开源作为 research preview；内部有 PL/形式方法/系统背景研究者（媒体信息）。
5. **自举与验证编译器**：Rattle 编译器用 Rattle 写，经 AnTT 运行的 stage 1 小编译器（AnTT 写的 reference 前端 + 验证过的简单后端）构建，再自举多次、最终两个 O3 逐字节一致；并提供"用 AnTT 单独重查后端证明"的路径。这体现"尽量缩小可信基 + 自举"的工程路线（虽然 stage 0 仍用 Cargo/Rust 构建 AnTT，最终 `rattle` 静态链接未验证的 AnTT/musl）。
6. **技术就绪度的时间窗口**：依赖类型（cubical/HIT，2018–2021）+ Rust（2015 起成熟）+ Iris/RustBelt/RefinedRust/Nola（2015–2025）+ 可执行 x86 模型（2020s）+ AI 证明代理（2025–2026）大致同时成熟，才让这种组合在 2026 年出现；早 5 年缺 AI 证明自动化与 Nola/RefinedRust；早 10 年缺 RustBelt/可执行 x86 模型。

### 5.6 时间线（1949–2026，压缩版）

| 年代 | 关键事件（史实，除非标〔仓库〕） |
|---|---|
| 1949–1969 | Turing *Checking a Large Routine*；McCarthy/Floyd/Naur 断言法；Hoare 逻辑（1969）；Dijkstra 最弱前置/guard command；Scott–Strachey 指称语义；Algol 60 |
| 1967–1989 | AUTOMATH；Martin-Löf 类型论；LCF（1972/1979）；ML（1973）；VDM/Z/B；HOL（1988）；Isabelle（1986）；Nuprl（1981/1986）；CoC/Coq（1984–89）；SPARK（1987）；Eiffel（1986/88） |
| 1990s | Standard ML/OCaml/Haskell（1990）；Coq 8（2004 前身）；Cayenne（1998）；Epigram（1999）；Agda（1999）；DML（1999）；分离逻辑（2001/2002）；ESC/Java、JML；ATS（2005）；Dafny（2005/2010）；Why3（2010，前身 Why 2001）；F*（2011）；Idris（2007–13）；CompCert（2006 起，CACM 2009）；seL4（SOSP 2009）；CakeML（POPL 2014） |
| 2010s | Rust 1.0（2015）；MIR RFC 1211（2015）；NLL/Polonius；Miri；Iris（POPL 2015/JFP 2018）；RustBelt（POPL 2018）；RustBelt Meets Relaxed Memory（POPL 2020）；RustHornBelt（PLDI 2022）；x86-TSO（CACM 2010）；Concurrent CompCert（2020）；Cho et al.（PLDI 2022）；CertiKOS（OSDI 2016）；Vale（2017/18）；F*/Low*/HACL*（2017）；Bedrock2（2022）；Lean 4（2021）；Verus（2021/OOPSLA 2023）；Creusot（2022）；Prusti；Kani（2021）；RefinedRust（PLDI 2024）；Nola（PLDI 2025） |
| 2026 | AnTT（约三个月大）；Rattle 公开（2026-12-17，GitHub，research preview）；AnTT 检查 Mathlib 翻译与 GRH 证明（仓库自述，未同行评审）；AI agents 参与开发/攻击；社区高度关注（媒体称 star 数小时 7k/周日 24k+） |

### 5.7 证据与判断的区分

| 类别 | 内容 |
|---|---|
| **仓库明确主张** | 三项目标（端到端验证/10× debug/<100ms 增量/O3 竞争）；exprc/zlib/ray tracer 定理；Mathlib >230k 定理与 GRH 1.4 GB 项检查；x86 模型启动 Linux/运行真实应用；自举 Stage 4/5 逐字节一致；AnTT 检查约 50 万行；Apache-2.0 |
| **仓库明确承认的局限/风险** | research preview、不维护、不接受贡献、未安全审计；source 无 formal semantics、前端 trusted；只有 MIR→bytes 被证明；最终 `rattle` 二进制未验证；模型匹配是测试非证明；AnTT 三个月、两套内核新、591 wrong yes/31 false accepted/8 open、缓存最弱、慢内核证明未公开、LEM/choice 相容性未证明；大量 known holes/误导性契约/前端 bug；性能与语言/库/工具链不完整；Open questions（effects、contract legibility、abort-freedom、liveness/constant-time、FFI、kernel、多目标、distributed、incremental adoption、toolchain/package management） |
| **仓库自述的历史归因** | Acknowledgments 与 `RELATED_WORK.md`、`antt/docs/sources.md` 列出的影响清单（§5.1 照录） |
| **公认 PL/形式化方法史实** | §5.2 年代、思想、代表成就与常见局限（部分年份近似；以论文/项目页为准） |
| **公开媒体信息（非一手）** | 发布日期、作者与背景、star 数、HN 讨论；技术细节不采用媒体说法 |
| **本报告判断** | "没有完全相同的公开组合"、最接近者排序、为什么以前没有/为什么现在、TRL 3–4 级、视频/报告建议；这些是检索与比较后的分析，不是仓库官方结论 |
| **未能核实/未纳入** | 未找到 Anthropic 官方长文/新闻稿；未找到独立第三方技术审计或基准复现；未复测官方性能数字；部分论文精确 DOI/会议年份未逐一核对；GRH 证明未经同行评审；慢内核 Lean 证明未公开；本机自举于 2026-12-22 00:44 已完成（附录 B） |

---

## 6. 补充章节：生态、局限、FAQ 与展望

> 用户问"你认为还有什么需要补充的"。除了前面已经融入的设计取舍、局限、历史与对比，本章补齐：现状与成熟度、完整局限清单、性能证据分级、工具链生态、上手路径（含本机 Windows/Docker）、常见误解 FAQ、开放问题、术语表。

### 6.1 现状与成熟度

**官方定性**：Rattle 与 AnTT 都是 **Research preview. Not maintained and not accepting contributions. Not security audited.** 不应部署，也不应用于验证不可信或恶意代码；AnTT 与 Rattle 都有已知漏洞，而且可能还有更多；不要与他人共享 AnTT/Bazel 缓存；`tools/` 与 `tests/` 下的脚本只适合可信输入〔`README.md` §Security considerations〕。

本报告的建议读法〔分析〕：

- 把它当成**一篇可运行、可阅读的"未来系统语言/验证基础设施"研究原型**，而不是可投产的工具；
- 看它时重点看"哪些环节被证明了、哪些被信任、证据强度如何"，而不是只看 demo 或 benchmark；
- 对它的每个数字/定理都默认为"作者自述、preliminary、待独立复现/审计"。

### 6.2 局限与缺失清单

#### 语言与编译器〔仓库 `GUIDE.md` / `REFERENCE.md` §What is missing〕

- 仅支持 **x86-64 Linux（无 glibc 路径；musl 静态链接）**；没有多架构/多 OS、没有 freestanding/kernel 目标。
- 缺少：`static mut`、`union`、`repr(packed)`、枚举上的 `repr(C)`/128 位 repr、`asm!`、`core::arch`、`include_bytes!`、过程宏、构建脚本、包管理器、`GlobalAlloc`、`read_volatile`、`#[link]`、`extern "system"`、extern 块中的 static；没有 generator；没有 unwinding（panic abort）。
- 标准库不完整：大多常用类型有，但缺少较罕见方法；不能启动进程；`os::linux` 只有部分系统调用（无 `mmap`、`mprotect`、`sigaltstack`、`io_uring`）；`Vec`/`Box` 可带 allocator，但 `String`/map/`VecDeque`/`Rc`/`Arc` 不能。
- 契约覆盖不完整：大部分标准库只证明安全，没有功能契约；很多迭代器产出、集合方法、`f64` 方法、`Cell`/`RefCell`/`OnceCell` 内容、`MaybeUninit` 模块等无法用于证明功能性质；`str/[T]/dyn` 不是类型带来一些 ergonomic 限制。
- 证明生成不完整：一些安全代码无法生成证明或生成"不检查"的证明（"compiler bug: the proof generated .. doesn't check"）；大函数/大 crate 可能超 AnTT 每声明 50M 步限制且 `rattle` 不能调高；trait/dyn/closure/async/`impl Trait` 等有大量已知限制与空定理风险（如 `Send`/`Sync`/`may_dangle` 的边界）。
- 泛型类型大小/嵌套深度/自包含无编译期检查，可能在运行时 abort（默认深度 128；类型表 256 MiB 地址空间）。
- 没有调试信息：可执行文件只有函数名，无行号/unwind 表；内联函数在 profile/断点中以调用者名出现；没有官方 Rattle LSP/编辑器插件（AnTT 有 LSP 但无官方客户端、无 Unicode 输入法）。
- 编译器自身可能挂起/耗尽栈或内存/在 AnTT 内 panic（`AnttMayPanic` 依赖 opacity）；宏契约设计仍是 provisional。

#### 验证与信任〔`THREAT_MODEL.md` / `THREAT_MODEL_DETAILS.md` / `antt/docs/overview.md`〕

- **前端未证明**（源码→MIR 是 trusted；已知静默错编/误接受的 bug，AI 审计发现约 40 个前端 bug，部分未公开列出）。
- **最终 `rattle` 可执行文件未验证**（静态链接未验证的 AnTT 与 musl；bootstrap 构建它时不查证明）；自举 Stage 1 定理假设 reference 的 MIR 永不 fault（未证明）。
- **AnTT 很新**：三个月大；两套内核/elaborator/tactic 仅数天到数周攻击历史；自 2026-08-31 记录 591 wrong yes（下界）、31 次错误陈述被接受、8 个 open；主内核曾被发现 4 个 `⊥` 证明（已修复）；缓存是"最弱部分"；慢内核 Lean 元定理未发表、不覆盖主内核/经典公理；组合部分在某些已发表定理之外；无外部人员逐行审阅。
- **规格可能错/弱/误导**（见 §4.6 列表）；存在量词忽略不变量、模式绑定、隐藏字段、按位置参数、可变化的常量、cell/atomic 对契约不可见等。
- **FFI**：外来函数契约是公理；一条假公理毁掉全部保证；只验证到 MIR；需额外信任后端/链接器/libc/运行时；被外部调用需 `proved=False`。
- **公理**：`lem`/`ac` 默认不可用，启用即打印并写入 `.verdict.axioms`；AnTT 与之相容是"预期但未证明"（univalence 反驳某些 choice 形式）。
- **资源耗尽**：栈/堆/线程/类型表/类型过大过深/自包含可 abort；"立刻栈溢出"满足任何契约；`limited_to` 不能排除类型溢出；没有进度保证。
- **时间/内存上界、侧信道/constant-time、liveness、IO 文件内容、分布式**：明确不声称；读文件到 EOF 需要假设输入有限；服务器/partial 代码/可 detach 线程的终止与死锁自由有明确限制；`SeqCst` 不证顺序一致性；`async` 只保证每次 poll 返回，不保证 future 完成。
- **构建/环境**：Bazel、规则、缓存、SHA-256 是可信基；不防御恶意源码/specs/构建文件/Bazel 模块、伪造/过期缓存、构建机器；验证期间保存文件可能得到旧文本的 verdict；机器假设（x86-64-v3、Linux 6.18 行为、无 debugger/`/proc` 改写等）不运行时检查；模型已知漏掉某些罕见执行。
- **库/链接**：库可能含 `unproved` 模块而仍构建成功；只应从已验证程序依赖其契约；`checked=take` 预检查证明把生产者加入可信基。
- **开源治理**：不维护、不接受贡献、没有路线图承诺；AnTT/Rattle 文档都说明逻辑/语法仍可能变化。

### 6.3 性能与基准：目标 vs 证据

| 声明 | 出处 | 证据强度/条件 |
|---|---|---|
| 调试构建比 Rust 快 10 倍；增量模式编辑到二进制 **<100ms** | `README.md`（"aims for"） | **目标**；所读文档没有测量方法/数据表；`.dev`/`--incremental`/`--watch` 提供机制，但无公开延迟数字 |
| O3 后端 "competitive with LLVM O3" | `README.md` | **目标/声称**；没有与 LLVM O3 的直接对照 benchmark 表；"fully verified, self-hosted O3 backend" 指后端源码有证明（可执行 `rattle` 自身未验证） |
| zlib 整文件解压约 **1.5× libdeflate** | `README.md`、`examples/zlib/README.md` | **官方 preliminary**：42 个未调参公开 held-out 文件；在单颗 AMD EPYC 9R45（Zen 5）上调优；无 streaming/preset dict；作者明确不声称是最佳/生产 zlib；benchmark 脚本可复现该机结果 |
| ray tracer 与 Intel Embree 4.4 接近 | `examples/ray_tracer/README.md` | **官方 preliminary**：大场景耗时 0.9–1.0×、小场景 1.2–1.6×；BVH 构建慢 4–5×；1280×720、12 vCPU 共享 Ice Lake Xeon、THP 开启、至少 3 次中位数、运行间约 10% 波动；**使用较早版本编译器、benchmark 未包含在仓库** |
| 自举 4–6 小时（12 核/32 GiB） | `rattle/README.md` | 官方声称；已有编译器时重建约 45 分钟；健康运行可以沉默一小时 |
| 测试约 90+45 分钟（12 核、32 GiB 内存、100 GB 盘） | `rattle/README.md` | 官方声称；测试运行未证明程序，建议沙箱；首次检查逻辑+std 约 5 分钟 |
| AnTT 构建 15–18 分钟、约 9 GiB；检查 Mathlib 冷启动约 6 分钟/16 核 | `antt/README.md`、`overview.md` | 官方初步；>230,000 定理；GRH 1.4 GB 项（未同行评审） |
| x86 模型可执行示例 | `x86-model/README.md` | 官方声称：启动 Linux 到 shell、运行 GCC/Python/Java JIT/nginx/Doom/Lean 等（分钟级）；模型与真实系统一致是测试不是证明 |

**判断**〔分析〕：zlib 与 ray tracer 有相对具体的实验设置（held-out、硬件、中位数、已知限制），可信度高于"10× debug / <100ms / LLVM O3"三个宣传性目标；但两者仍不能直接外推到你的工作负载。报告/视频里应统一说"**官方初步结果，未独立复现**"。

### 6.4 工具链与生态

| 方面 | 现状〔仓库〕 |
|---|---|
| 构建系统 | Bazel（Bazelisk 装为 `bazel`）；`rattle_library`/`rattle_binary`；crate 目录 `src/`、`specs/`、`proofs/`、`lemmas/`、`BUILD.bazel`；可用 `rattle_logic` 引入额外 AnTT 库（Mathlib 完整 target 目前缺失） |
| 快速迭代 | `bazel run //PKG:NAME.dev`（增量、`--only PREFIX`、不产生 verdict）；`NAME.tests.dev`；`rattle build --unproved --incremental/--watch`（无 Bazel、无保证） |
| 跳过证明 | `proved=False`（crate 级）、`unproved`（模块级）、`--unproved`；已验证 crate 不能依赖 `proved=False`；`--define checked=off` 仅用于沙箱测试；`--define checked=take` 信任预检查证明生产者 |
| 格式化/工具 | `tools/format`（Wadler/Oppen pretty printer，rustfmt 风格）；`tools/tracer`（类 Tracy 的分区计时/DWARF frames）；`rattle expand`（宏展开）；`antt fmt`；`antt lsp`（stdio LSP）；`antt print`/`info`/`type`/`nf`/`report`/`tokens`；`antt-core`（慢内核重查） |
| 宏 | `macro_rules!` 可写契约/ghost 成员/标记，但文档标为临时特性且有明确限制；没有过程宏/构建脚本 |
| AI 支持 | 仓库自带 `skills/rattle` 与 `skills/antt` 两份 Agent Skills；AnTT 专门为 agent 规模验证设计；`?` 空洞、`antt print`、错误可操作 |
| 包管理/依赖 | **没有** Cargo/registry/crates.io 等价物；依赖用 Bazel label + 源码/`third_party`；FFI 调 C/其他语言会引入公理并失去端到端定理；"工具链与包管理"是 README 明列的开放问题 |
| 示例/库 | `examples/`: exprc（验证编译器）、zlib（验证压缩）、ray_tracer（验证光追）、chunks（并行）、rounding；`tests/first_programs`（一批 Rust 方言小程序）；Mathlib 翻译（>230k 定理）；GRH 证明（未同行评审）；x86 模型示例 |
| 编辑器 | AnTT：TextMate + tree-sitter 语法、LSP 服务端（无官方客户端、无 Unicode 输入法）；Rattle：语法/工具文档较薄，本报告未在所读文档中发现官方 Rattle LSP/编辑器插件 |
| 社区/治理 | research preview、不维护、不接受贡献；公开报道关注高（star/HN 讨论），但官方没有承诺长期维护；社区 fork 已出现（媒体/公开信息） |

### 6.5 谁适合用、谁不适合、如何上手

**适合**〔分析〕：

- 形式化方法/程序语言/类型论/验证编译器方向的研究者与研究生（可读源码、跑实验、对照 Lean/Coq/Verus）；
- 想学习"从高层规格到机器码端到端验证"完整工程的工程师（exprc/zlib/ray_tracer 是很好的案例）；
- 高保障原型（密码学、内核外设、分配器、安全关键算法）的探索者：先从 Rust dialect 拿内存安全，再逐步加契约；
- AI/LLM 辅助软件工程研究者：观察"模型生成契约/证明 → 验证器拒绝 → 人改规格"闭环，以及 skills 如何约束模型；
- 评估"AI 时代验证基础设施"政策/标准的人。

**不适合**：

- 生产部署、长期维护产品、需要 SLA/安全审计/责任主体；
- 需要 Windows/macOS/ARM/RISC-V、glibc、内核/裸机/实时系统；
- 依赖 crates.io 生态、过程宏、build script、C/C++ 互操作；
- 需要完整调试器体验/IDE 支持；
- 需要证明时间/内存上界、侧信道安全、liveness；
- 资源受限的 CI/笔记本（自举建议 32 GiB、测试 100 GB 盘）；
- 希望平滑迁移现有 Rust 项目（没有增量采用方案，方言有已知 gotcha/限制）。

**官方上手流程（x86-64 Linux）**〔`rattle/README.md`〕：

1. 环境：x86-64 Linux + AVX2、16 GiB 内存（自举 32 GiB）、约 10 GB 磁盘（测试 100 GB）、网络、gcc、Bazelisk（作 `bazel`）、rustup、Bash 4.4+、GNU coreutils 8.31+，并准备同级的 `../x86-model` 目录。
2. 构建 AnTT 与自举编译器：在 `antt/` 下 `rustup target add x86_64-unknown-linux-musl`；在 `rattle/` 下 `./bootstrap.sh`（4–6 小时；结束时 `build/rattle`）。
3. 最小验证：`echo hello | bazel run //tests/programs/cat`；`bazel test //tests/runner/stack:stack_test`。
4. 阅读：先 `rattle/docs/GUIDE.md`，再查 `REFERENCE.md`、`BY_HAND.md`、AnTT `docs/primer.md`；AI 工具加载 `skills/` 下两份 SKILL。
5. 写第一个程序：从 `#![dialect(Rust)]` 或 `.rs` 开始拿内存安全（无契约/proofs/）；再写 `#[total]` + `ensures` + `specs/` + `proofs/`；用 `.dev` 看 open goals，最终完整 `bazel build` 拿 verdict。参考 `tests/programs/cat`、`exprc`、`tests/programs/vec`。
6. 不想装 Bazel：按 README"Building without proofs"用 `rattle build --unproved`，仅用于快速迭代，**无任何保证**。

**本机 Windows 11 + Docker Desktop 经验**〔实测 + 记录〕：

- 宿主机 Windows 11 x86-64，AMD Ryzen 7 9800X3D（16 线程），约 31 GB 内存、约 150 GB 可用磁盘；Docker Desktop（WSL 2）在 `.wslconfig` 设 `memory=26GB`、`swap=24GB`；Docker 走宿主机 Clash 代理 `http://host.docker.internal:7897`；apt 换清华镜像。
- 镜像 `rattle-env`（Ubuntu 24.04 + gcc/git/tmux/python3 + Bazelisk + rustup nightly-2026-08-15 + musl target）；容器 `rattle-dev`；命名卷 `rattle-work` → `/workspace`、`rattle-bazel-cache` → `/root/.cache/bazel`；源码 `/workspace/rattle`。
- 经验/坑：**不要用 Windows 目录 bind mount 工作区**（Bazel 海量小文件 IO 会极慢）；用命名卷；自举需要数小时，**必须关闭插电自动睡眠**（我们曾把 `powercfg /change standby-timeout-ac 0` 设为 0，否则会像本次一样被中断 11 小时）；Docker Desktop 也可能随宿主会话重启而停止，容器进程会死，Cargo 增量产物还在卷里，重跑 `run_bootstrap.sh` 可续；资源贴近下限（26 GB + swap），测试前评估磁盘与内存；不要在自举/验证期间修改 `/workspace/rattle` 源码；完整测试建议放到容器内 tmux/后台并记录日志/退出码。
- **截至本报告写作时**：Stage 1 进行中，未完成；没有本机跑出的 Rattle 程序输出/耗时数据。自举完成后，自动化会继续按 README 跑 `cat` 冒烟、`stack_test`、完整测试并汇报，届时再补实测附录。

**Apple Silicon macOS 社区移植版实测（另机）**：不用 Docker，直接下载 release 资产并在本地 prefix 使用 `rattle/tools/rattle-mac/build.sh` 与 `rattle-prove`。已跑通：hello world（约 2.3 s）、契约程序 proved 构建（`next(41)` 通过、退出 42；首次证明含 logic+std 实测 927 s、缓存 6.7 GB，缓存后约 27–47 s）、拒绝演示（`next(42)` 被拒、`build.sh` exit 5、不生成可执行文件）、proved hello 的 `RATTLE_SHIM_LOG=2` 观察（`write` 系统调用经运行时 shim）。这是非官方社区移植，证明的是 MIR，不能替代官方自举/官方测试；细节与命令见附录 B.5。

### 6.6 常见误解 FAQ

**Q1：Rattle 是不是 Rust？能直接当 Rust 用吗？**
不是。它借用了 Rust 的语法、所有权/借用、MIR、标准库形状，但语义不同：默认线性类型、运算符产生证明义务、panic 直接 abort、没有 unwind、契约是语言特性。可以用 `#![dialect(Rust)]` 或 `.rs` 进入 Rust 方言（溢出/越界 panic、浮点可 NaN、声明类型可 drop），像 Rust 一样起步拿安全证明，但方言不能写契约，且有 lookup/derive/edition 等已知 gotcha；它不是兼容 Rust 生态的编译器。

**Q2：能直接用 cargo / crates.io 吗？**
不能。Rattle crate 不是 Cargo 包，构建由 Bazel 驱动；没有 registry、build script、过程宏；`cargo` 只用于构建 AnTT（Rust 实现）与 bootstrap 镜像。第三方库需源码放进仓库/`third_party`、写 `rattle_logic`，或通过 FFI（带公理代价）。

**Q3：证明会不会拖慢程序运行？**
证明和 ghost 字段/契约都在编译期存在，运行时没有 proof 代码；运算/索引的运行时检查被证明消除（不是优化器碰运气），所以已证明程序的性能主要取决于 O3 后端与实现本身（官方示例接近 C 库性能，但都是 preliminary）。**慢的是编译/验证时间**（自举 4–6 小时、全量测试数小时、大 crate 可能撞步数上限），不是运行时。

**Q4：证明错了会不会带漏洞？**
"证明通过"不等于"没有漏洞"：① 证明项由 AnTT 检查，proofs 不能留洞/自加公理；② **规格可能写错/写弱/有歧义**（如 `Some LIMIT` 模式绑定、可变常量、cell 不可见），或 FFI 公理为假；③ 可信基（AnTT 内核/elaborator/缓存、前端、MIR 语义、x86/Linux 模型、驱动、`rattle` 二进制）可能有 bug。仓库已列出多个开放 hole/前端 bug，因此明确不得用于生产。

**Q5：安全代码会不会有 UB？**
经过验证且不含外来代码的构建，在可信基正确、模型假设成立的前提下，对任意输入与线程调度无 UB（MIR 层面；堆错误由 `core/alloc/heap/global/std` 契约排除）。但未证明构建（`--unproved`/`proved=False`/`unproved` 模块）没有任何保证，连安全代码都可能破坏内存；另外"无 UB"不等于"不 abort"——资源/类型表/类型溢出允许中止。

**Q6：`unsafe` 怎么处理？**
`unsafe` 不是关闭验证，而是标记"借用检查器不够、要在逻辑里证明安全"的地方；已验证构建中 `unsafe` 代码与安全代码一起被证明。原始指针需要分离逻辑手写证明（`BY_HAND.md`）；`asm fn` 机器码与 body 都对契约证明；`#[may_dangle]`、`impl Owns`、unsafe trait impl 有专门规则。依赖外来函数或由外部调用则超出端到端范围。

**Q7：能用于生产吗？**
不能。Research preview、不维护、不接受贡献、未安全审计；README/威胁模型明确不要用于部署或验证不可信/恶意代码；已知开放漏洞与前端 bug；仅 x86-64 Linux、无包管理、调试信息不足。

**Q8：和 Verus 有什么区别？**
Verus 在 Rust 子集内写规格/证明、用 SMT（Z3）求解，再经 rustc/LLVM 编译；它没有到机器码的端到端定理，rustc/LLVM/Z3 都在可信基。Rattle 是新语言 + 独立证明助手 AnTT + RustBelt 系程序逻辑 + 验证后端 + x86/Linux 模型；代价是语言/生态/工具链不成熟、要学 AnTT、当前限制多。二者都面向"高保障 Rust 风格代码"，路线不同。

**Q9：和 Lean / Coq / Agda 有什么区别？**
它们是通用证明助手/函数式语言，强项是数学形式化与可抽取程序；不提供 Rust 式所有权/借用、线性类型、系统级内存模型到机器码字节的完整链条。Rattle 用 AnTT（也借鉴 Agda/cooltt）验证系统程序，并把 Mathlib 翻译到 AnTT 检查；x86 模型同时有 Lean 版与 AnTT 版。是互补/借鉴关系，不是简单替代。

**Q10：为什么编译/验证这么慢？**
自举有 6 个阶段且最后两轮 O3 逐字节比对；完整构建重检整个 crate 的证明（含 `#[test]`）；首次还检查逻辑与标准库；AnTT 证明项巨大且内核/缓存实现复杂；大函数/crate 可能撞步数/内存上限；手写分离逻辑/浮点 `_nearest` 证明有慢路径；测试跑的是未证明/未优化模式；我们的 Docker/WSL 还叠加 26 GB 内存上限与 swap。加速手段：`.dev` 增量 + `--only`；`rattle build --unproved`（无保证）；但 `.dev` 不给最终 verdict，最终需完整构建。

**Q11：没有包管理，第三方库怎么办？**
只能源码放进同一 Bazel 仓库/`third_party`；或为 AnTT 扩展库写 `rattle_logic`；或通过 FFI 调 C/其他语言，但外来函数契约成为公理（假公理作废全部保证），且含外来代码的程序只验证到 MIR。包管理与增量采用在 README Open questions 中。

**Q12：AI 在 Rattle 里扮演什么角色？**
仓库明确以"LLM 写大多数代码时形式化验证是关键"为动机；提供两份 Agent Skills；AnTT 的隐式/instance 求解偏向可预测性，支持 holes 交互，面向 agent 生成的大规模验证代码；Mathlib/GRH 的翻译检查由 AI 与工具完成（GRH 未同行评审）；AI agents 也参与审计/攻击并发现大量 bug。但 AI 生成物仍由内核检查，skills 明确禁止削弱契约；"规格是否正确"仍需人审。

**Q13：只能在 x86-64 Linux 上跑吗？ARM/macOS/Windows 呢？**
官方当前只支持 x86-64 Linux（静态 musl、基线 x86-64-v3/AVX2；AVX-512 代码需假定相应特性）；Windows 只能通过 WSL 2/Docker 的 Linux 用户态间接使用（我们的方案）。Apple Silicon macOS 有社区移植 `punnerud/rattle-macos`（`rattle-mac` 构建、`--prove` 证明；本文附录 B.5 已实测跑通 proved 构建与拒绝演示），但它是非官方产物、证明检查 MIR、ARM64 后端/链接器/运行时尚为 trusted，且调用 Rust/C 的程序暂不能 proved。多目标、多 OS、kernel freestanding target、更大规模分布式定理都是 Open questions。

**Q14：能证明程序一定终止、不泄漏、constant-time 吗？**
终止：只有 `#[total]`/`total_if` 在公平运行假设下证明终止（且 total 不能做 IO；仍允许资源耗尽 abort）；内存/时间上界、侧信道、liveness 明确不声称，是 open questions；泄漏不排除（线性类型也不防泄漏：`Rc` 环、static、`Slot`）；`async` 不保证 future 最终 ready。

### 6.7 开放问题与路线图（仓库列出）

〔`README.md` §Open questions〕：

1. **效应（Effects）**：契约能说系统调用/panic/不终止，但每种语句有各自机制；能否在表面语言用统一 effect system？
2. **契约可读性（Contract legibility）**：如何让不熟悉 AnTT 的读者读懂契约，设计采用形式化方法的"pit of success"？
3. **栈/堆溢出的 abort-freedom**：语义模型了栈/堆溢出，但还没有机制在契约中排除它们并传给优化后端；资源边界如何表达？
4. **liveness 与 constant-time**：能证终止，但不能证活性、时序/侧信道安全。
5. **FFI 证明**：调用 C 的契约是公理，没有跨语言组合定理；如何轻松组合跨语言定理？
6. **Kernel 开发**：需要 freestanding target、硬件模型、非标准调用约定汇编 stub。
7. **更多目标**：目前仅 x86-64 Linux、无 glibc；跨架构/OS 的库证明怎么做？
8. **规模化验证**：目前只验证单个用户态 Linux 进程；如何扩展到大型分布式系统定理？
9. **增量采用**：如何让 Rattle 容易逐步嵌入现有 Rust crate graph 及其他语言生态（JS/JVM/.NET）？
10. **工具链与包管理**：目前假设 monorepo + Bazel，没有 package registry。

其他值得关注的非官方观察〔分析〕：完整 Mathlib Bazel target 缺失；`rattle` 无法提高 AnTT 步数上限；无官方 Rattle LSP/编辑器插件；宏契约设计 provisional；逻辑"beyond the choice tree... may still change"；文档中"一些安全代码无法生成证明/生成不检查的证明"；对真实硬件的模型一致性需要持续测试；AI 生成的规格/证明需要独立审阅流程与慢内核重查。

### 6.8 术语表

| 术语 | 含义 |
|---|---|
| Rattle | Anthropic 的 Rust 风格、可验证系统编程语言/编译器/标准库；research preview |
| AnTT | Rattle 的依赖类型证明助手（predicative Cartesian cubical type theory，Agda/cooltt 风格），读作 "ant" |
| x86-model | x86-64 处理器与 Linux 用户态进程的形式模型（Lean + AnTT 双实现，可执行） |
| MIR | 编译器中间表示；Rattle 的语义、契约与证明以 MIR 为中心 |
| 契约 / contract | `requires`/`ensures`/属性等；子句是 AnTT 命题，不运行 |
| ghost | 只存在于证明中的字段/成员/代码；运行期擦除 |
| `#[total]` | 不 panic 且（无线程饥饿时）终止；系统调用可能阻塞，所以 total 不做 IO |
| linear / `Drop` / `Copy` | 默认线性类型须恰好消费一次；`Drop` 仿射可出作用域并析构；`Copy` 可复制无析构 |
| Rust dialect | `#![dialect(Rust)]` 或 `.rs`：溢出/越界 panic、浮点可 NaN、声明类型可 drop，可不写契约拿 safety verdict |
| verdict | 通过证明的整程序产物（`NAME.verdict`）及验证结论；`.dev` 不产生 verdict |
| axioms | 允许使用的公理（如 `Prim.Axiom.lem`/`ac`），验证时打印并写入 `.verdict.axioms` |
| `proved = False` / `unproved` | 跳过 crate/模块级证明；已验证 crate 不能依赖；无任何保证 |
| `rattle_library` / `rattle_binary` | Bazel 规则；crate 的 `src/`、`specs/`、`proofs/`、`lemmas/` 与 `BUILD.bazel` |
| bootstrap stages | Stage 0 Cargo 建 AnTT；1 AnTT 建迷你编译器；2 完整编译器；3 dev；4/5 O3 且逐字节匹配 |
| twin | 在 AnTT `specs/` 中复刻 Rattle 参考函数供契约引用；不需信任（不一致则证明失败） |
| 分离逻辑 / `Triple` | 验证 unsafe/指针/并发的程序逻辑基础（Iris/RustBelt 系） |
| Mathlib / GRH | Lean 数学库与广义黎曼猜想证明；已翻译到 AnTT 检查（GRH 未同行评审） |
| 可信基 trusted base | 必须信任才能断言验证结论正确的部分（AnTT、前端、语义/逻辑定义、模型、驱动、二进制、构建等） |
| Agent Skills | 仓库 `skills/` 下供 AI agent 加载的 `rattle`/`antt` 技能说明 |

### 6.9 本报告认为还值得补充的视角

1. **验证的哲学与经济学**：证明器便宜、规格与证明贵；对哪些系统值得形式化？维护证明的成本由谁承担？如何衡量"可信基大小"与"证明复用"的收益？
2. **规格审查（Spec review）方法论**：既然验证器不保证规格符合意图，需要独立于证明的规格审查、契约测试/变异测试（故意改函数体看是否拒绝）、重要契约的 `antt print`/慢内核重查、跨 crate 审计。
3. **AI + 验证的评估科学**：如何度量 AI 写证明的成功率/作弊率？"编译通过"作为 RL 奖励的奖励黑客（reward hacking）风险；Mathlib/GRH 演示的可复现性与同行评审。
4. **教育与可读性**：AnTT 的 Unicode/依赖类型、分离逻辑手写证明对普通工程师门槛很高；GUIDE 写得好，但仍需要更多"从 Rust 到 Rattle"的渐进教程/案例研究。
5. **可复现实验**：复测 zlib/ray tracer 基准、记录环境/版本/随机种子；在真实硬件上 fuzz 模型；独立审计 AnTT 内核/缓存；验证前端与 MIR 之间的形式语义是核心开放问题。
6. **生态与治理**：不维护/不接受贡献的模式如何持续？社区 fork（公开信息称已有）会不会分叉？Bazel 重门槛与包管理缺失对采用的影响。

---

## 7. 结论与评价

### 7.1 十个结论

1. **Rattle 是真实且完整的工程系统**：语言、自举编译器、程序逻辑、标准库、依赖类型证明助手、x86/Linux 可执行模型、验证后端、示例与 agent skills 都在一个开源仓库里，规模约 50 万行 AnTT + 12 万行编译器 + 21 万行库代码，不是概念 demo〔仓库 + 实测统计〕。
2. **它的核心创新是"组合"而不是单一理论**：Rust（语法/所有权/MIR/std/Polonius）+ RustBelt 系程序逻辑（Iris/RustBelt/RefinedRust/Nola 等）+ MiniRust/Miri 语义 + CompCert/Concurrent CompCert 验证编译 + Agda/cooltt/cubical/HIT（AnTT）+ x86-TSO/可执行模型 + Swift/LLVM/Zig 编译器工程 + 自举 + 面向 agent 的证明工作流。
3. **准确性的来源是分层的**：默认线性类型 + 所有权/借用 + 运算符证明义务 + 类型不变量/Model + 契约/幽灵状态 + 小内核重查 + 后端语义保持证明 + x86/Linux 模型 + 显式公理边界。不是"编译器更聪明"，而是"把正确性责任变成可检查的数学对象"。
4. **它把 unsafe、并发、弱内存、内联汇编、浮点/SIMD 都纳入同一套验证**：zlib（含 AVX-512 内联汇编）、ray tracer（AVX2/BVH/线程/物理渲染方程）和 exprc（验证编译器）是很有说服力的可行性证据（官方 preliminary）。
5. **它站在 60 年 PL/形式化方法史上**：以前有大量先驱（Hoare/Floyd/Dijkstra、ML/Haskell、Coq/Agda/Lean、Dafny/SPARK/Why3、F*/Low*、ATS、Verus/Creusot/Prusti/Kani、CompCert/CakeML/seL4/CertiKOS/Bedrock2、RustBelt 系），但此前没有完全相同的公开组合。
6. **为什么以前没有/没流行**：Rust 式所有权+弱内存逻辑直到 2018–2025 才成熟；依赖类型规模/缓存/可预测 elaborate/自动化不足；验证编译与可执行 x86 模型出现得晚；证明成本高、专家稀缺、缺少 AI 证明自动化；库/生态/工具链/包管理/FFI/多平台门槛；学术与工程激励不同。
7. **为什么是 2026**：上述技术（Rust 生态、Iris 系逻辑、AnTT、可执行 x86 模型）与 AI 证明代理恰好在同一时间窗口成熟；Anthropic 的"LLM 写大多数代码 → 形式验证是关键"愿景与资源推动了这次公开集成。
8. **但保证是有条件、有边界的**：规格可能错/弱/误导；前端未证明；最终 `rattle` 可执行文件未验证；x86/Linux 模型与真实硬件一致是测试不是证明；AnTT 很新、有已知 wrong yes/漏洞记录；FFI 公理可毁掉全部保证；资源耗尽/时序/侧信道/分布式不在保证内；"立刻栈溢出"都可满足契约。
9. **成熟度仍是研究预览**：自举 4–6 小时、全量测试数小时、仅 x86-64 Linux、无包管理/过程宏/完整调试信息、语言/库/证明生成不完整、不维护且不接受贡献、未安全审计。**不适合生产；推荐用于研究/教学/高保障原型/AI 验证研究。**
10. **对 AI 时代的意义大于它当前的产品成熟度**：它提出了"验证而不是生成是瓶颈"的工程答案，把"规格作为人类审阅对象、证明作为 AI 批处理工作、内核作为不可作弊的验收器"变成可运行原型；它同时也提醒我们：**形式化验证能证明代码符合规格，但不能代替对规格与可信基的审查**。

### 7.2 成熟度评估（本报告判断，非官方）

| 维度 | 成熟度（1–9）〔分析〕 | 依据 |
|---|---|---|
| 理论/程序逻辑 | 4–5（研究前沿，原则可行） | Iris/RustBelt/RefinedRust/Nola 已发表，但 Rattle 逻辑仍称可能变化；无 weakest precondition；无泛化归纳；多项 limits |
| Rust 式前端与 MIR | 5–6（工程可用但不可信） | Rust 生态/MIR 经验成熟；前端有已知错编/契约歧义，source 无形式语义 |
| AnTT 证明助手 | 3–4（功能惊人但信任早） | 三个月大；两 kernel/elaborator 新；591 wrong yes/31 false accepted/8 open；缓存最弱；慢 kernel 证明未公开 |
| 验证编译（MIR→bytes） | 4–5（定理链有前景） | 后端按 CompCert 等证明；AnTT 检查；但最终 `rattle` 二进制未验证，前端/模型 trusted |
| x86/Linux 模型 | 4–5（模型工程前沿） | 可执行、能跑 Linux/应用；但匹配是测试非证明，排除 rare runs/SEV/TDX/FRED/PT |
| 自动化（tactic/SMT/LLM） | 3–4（agent 辅助有突破，通用自动化弱） | tactic 无归纳；大量手写证明/20+ 次迭代；AnTT 为 agent 优化；Mathlib/GRH 展示规模 |
| 性能/编译时间 | 3–4（目标激进，数据 preliminary） | zlib/ray tracer 初步接近 C 库/Embree；10× debug/<100ms/LLVM O3 目标无公开实测表；自举 4–6 小时 |
| 生态/工具链/采用 | 2–3（实验性） | 仅 x86-64 Linux 无 glibc；Bazel monorepo；无包管理；语言/库不完整；不维护/不接受贡献/未审计 |
| **综合** | **约 3–4（研究预览）** | 不是生产语言；是很有价值的端到端验证研究平台 |

### 7.3 给不同读者的建议〔分析〕

- **如果你做 PL/形式化方法研究**：必读 `RELATED_WORK.md`、`logic/README.md`、`antt/docs/overview.md`；值得复现 `exprc`/`zlib`/`ray_tracer` 并尝试审计 AnTT 缓存/前端/逻辑。
- **如果你做系统/安全工程**：关注其"契约 + 线性类型 + 验证后端"的思想；短期可借鉴契约/测试/形式化方法到现有 Rust/C 项目（Verus/Kani/Prusti 等），不要把 Rattle 上生产。
- **如果你做 AI 编程工具/评测**：Rattle 的 agent skills、holes、可预测求解、以及"验证器拒绝"反馈循环是很好的实验平台；注意奖励黑客与规格错误问题。
- **如果你只是好奇/准备做视频**：抓住三条主线——"Rust 的壳、契约的心、从规格到机器码的证明链"；"为什么准确性来自把运行时责任变成静态证明"；"为什么它是 60 年历史的集成而非石头里蹦出来"；并诚实地讲局限。

---

## 8. 视频制作建议

> 完整的分镜表、要点与口播提示见配套文件 [`video-script-zh.md`](video-script-zh.md)。这里给最关键的决策建议。

### 8.1 推荐叙事主线（15–18 分钟）

1. **钩子（0:00–1:00）**：一个程序，契约写着"生成的可执行文件打印的正好是解释器的结果"，而我们能从数学上证明它——这就是 Rattle 的 `exprc` 示例：`echo '1 2 add 7 mul neg' | cli > program && ./program` 输出 `-21`〔官方示例；需真实运行或标注预录〕。
2. **问题（1:00–2:30）**：测试只覆盖有限输入；Rust 保证内存安全但不保证功能正确；LLM 写大多数代码后，"测试全绿"更容易被作弊/过拟合；形式验证成为关键验收标准。Rattle 三件套介绍。
3. **语法与核心概念（2:30–5:30）**：Rust 的壳 + 线性类型 + 运算符即证明义务 + `requires`/`ensures`/`total` + 证明是填 record + AnTT 速览 + 可信基边界图。展示 `max` / `Even` / `Vec::at`。
4. **代码演示：证明与拒绝（5:30–8:30，最有冲击力）**：先让 `max` 或 `separate/a` 构建通过，再故意改错函数体（或删 `requires`）展示验证器失败/未闭合目标；展示 `Some LIMIT` 误导契约或 `--unproved` 无保证对比。**需要真实运行**；官方自举完成前，可先用已实测的 macOS 社区移植版 proved 构建/拒绝演示录屏（附录 B.5：`next(41)` 通过并退出 42；`next(42)` 被拒、exit 5、不生成可执行文件），画面和口播须注明是社区移植版、证明对象为 MIR。
5. **示例与性能（8:30–11:00）**：exprc 顶层定理、zlib 三种实现同一契约（含 AVX-512 内联汇编被证明）、ray tracer 从渲染方程到 SIMD/线程（形式化还发现 z-fighting bug）、Mathlib/GRH 规模；性能数字一律说"官方初步结果"。
6. **历史与谱系（11:00–12:30）**：Rust/Polonius、RustBelt/Iris/RefinedRust、MiniRust/Miri、CompCert、Agda/cooltt/cubical、Lean/Mathlib、x86 模型、AI agents；"以前有没有"的回答：零件都有先驱，组合是新的；"为什么以前没有/为什么现在"的时间线。
7. **局限与风险（12:30–14:30）**：research preview、不维护/不接受贡献/未审计、仅 x86-64 Linux、无包管理、前端未证明、AnTT 新/缓存最弱、模型测试非证明、FFI 公理、资源耗尽/时序侧信道不保证、"规格可能错"；红黄绿灯图。
8. **结论与行动（14:30–16:30，可 Q&A 到 18:00）**：谁该关注/谁别碰；如何试（Linux 官方流程；本机 Docker 进度与 macOS 社区移植版实测如实说）；值得关注的三个理由 + 三个待观察问题。

### 8.2 最有说服力的三类真实画面

1. **验证器拒绝**：先通过、再破坏函数体/契约，构建失败并打印 open goal/反例——比任何 PPT 都有说服力（附录 B.5 的 macOS 社区移植版已可实际录制这一画面）。
2. **`.dev` 增量 vs 完整 `bazel build`**：展示迭代速度与最终 verdict 的区别（`.dev` 不给最终 verdict）。
3. **可执行文件真实输出**：`exprc` 输出 `-21`、zlib round-trip、ray tracer 小图（若资源允许）。

### 8.3 事实核查"红绿灯"

| 可以说（有仓库依据） | 要加限定词 | 不要说/不要暗示 |
|---|---|---|
| Rust 风格语法 + 契约 + AnTT 证明 + 自研验证后端 + x86 模型 | 10× debug 快、<100ms 增量、O3 与 LLVM O3 竞争 → **官方目标**，尚无公开实测表 | "已经比 Rust 快 10 倍/已经超越 LLVM" |
| zlib 三种实现同一规格、约 500 行参考 decoder、AVX-512 内联汇编也被证明 | zlib 1.5× libdeflate → **官方 preliminary**，Zen 5、held-out 42 文件、缺 streaming/preset dict | "独立评测证明 zlib 最快/全面超过 libdeflate" |
| exprc 定理：生成程序打印解释器结果；`#![total]` 终止/不 panic | 顶层定理只到 x86/Linux 模型与显式环境假设；CLI 驱动只有内存安全 | "整个编译器二进制已被完全验证" |
| Mathlib >230k 定理翻译检查、GRH 1.4 GB 项已检查 | GRH 证明未同行评审；Mathlib 检查约 6 分钟/16 核是 preliminary；翻译而非直接使用 Mathlib | "Rattle 证明了黎曼猜想/已通过同行评审" |
| 已验证构建对任意输入/调度无 UB（假设可信基正确） | 前端未证明、最终 `rattle` 二进制未验证、FFI 只到 MIR、模型匹配是测试非证明；资源耗尽/时序/侧信道不保证 | "证明过了就绝对安全/绝无 bug" |
| 以前有很多先驱，但完整组合是新的 | "最像"判断是分析；未做穷尽检索 | "这是人类第一门可验证语言/以前没人想到" |
| 本机 Windows Docker 官方自举已成功（00:44 EXIT 0；Stage 4/5 一致；冒烟通过；proved 307 pass） | 说"自举成功、冒烟通过、proved 测试通过"；`//...` 首轮 4091/4092，唯一失败项单独重跑通过 | "全套 4092 个测试一次全绿"（首轮有 1 个超时后单跑通过） |
| macOS 社区移植版已跑通 `proved` 构建与拒绝演示（见附录 B.5） | 社区移植、非官方；proof 检查 MIR，ARM64 后端/链接器/运行时 trusted；不能当成官方自举/官方测试结果 | "官方 macOS 版本/官方完整验证已通过" |

---

## 附录 A：参考资料与源码索引

### A.1 仓库文档（本地副本在 `research/`）

- 总览/安全/许可/开放问题：`research/README.md`（原仓库 `README.md`）
- Rattle 自述/构建/自举/测试/目录：`research/rattle-README.md`；`research/rattle-docs/GUIDE.md`；`research/rattle-docs/REFERENCE.md`；`research/rattle-docs/MACROS.md`
- 威胁模型：`research/rattle-docs/THREAT_MODEL.md`、`research/THREAT_MODEL_DETAILS.md`
- 自举/后端：`research/bootstrap-README.md`、`research/bootstrap-BACKEND.md`、`research/reference-README.md`、`research/reference-RULES.md`
- AnTT：`research/antt-README.md`、`research/antt-docs/overview.md`、`research/antt-docs/tooling.md`、`research/antt-docs/sources.md`、`research/antt-docs/primer-language.md`、`research/antt-docs/what-accepted-says.md`
- 逻辑/核心库：`research/logic-README.md`、`research/core-README.md`
- 示例：`research/exprc-README.md`、`research/zlib-README.md`、`research/ray_tracer-README.md`、`research/rattle-examples/chunks/README.md`、`research/first_programs/README.md`
- x86 模型：`research/x86-model-README.md`
- 相关研究：`research/RELATED_WORK.md`
- AI skills：`research/skills/rattle/SKILL.md`、`research/skills/antt/SKILL.md`
- 本机记录：`SOUL.md`、`rattle-docker/` 下 Dockerfile/脚本

### A.2 公开信息（发布/作者/社区，非技术权威）

- GitHub 仓库：<https://github.com/anthropics/rattle>
- 36kr/InfoQ（发布时间、作者背景、AI 迁移背景、首日解析器 bug 报道）：<https://eu.36kr.com/zh/p/4118543804600585>
- 36kr/机器之心（star/HN）：<https://eu.36kr.com/en/p/4118320614428935>
- The Next Web：<https://thenextweb.com/news/anthropic-rattle-programming-language-formal-verification>
- Dataconomy：<https://dataconomy.com/2026/12/21/anthropic-releases-rattle-to-verify-ai-written-code/>
- ShiftDelete：<https://shiftdelete.net/en/anthropic-rattle-rust-like-language-formally-verified-code>
- IT之家：<https://www.ithome.com/1/044/616.htm>
- Modestas Valauskas, *Three bugs in Anthropic's verified Rattle parser*（2026-12-19）：<https://modulovalue.com/blog/bugs-in-a-verified-parser/>

### A.3 主要 PL/形式化方法文献（按仓库 Acknowledgments / RELATED_WORK 索引）

- Hoare 1969：<https://doi.org/10.1145/363235.363259>；Reynolds 2002 分离逻辑：<https://doi.org/10.1109/LICS.2002.1029817>
- Iris from the Ground Up（JFP 2018）：<https://www.cambridge.org/core/journals/journal-of-functional-programming/article/iris-from-the-ground-up-a-modular-foundation-for-higherorder-concurrent-separation-logic/26301B518CE2C52796BFA12B8BAB5B5F>
- RustBelt（POPL 2018）：<https://doi.org/10.1145/3158154>；RefinedRust（PLDI 2024）：<https://pldi24.sigplan.org/details/pldi-2024-papers/46/RefinedRust-A-Type-System-for-High-Assurance-Verification-of-Rust-Programs>；Nola（PLDI 2025）：<https://pldi25.sigplan.org/details/pldi-2025-papers/5/>
- CompCert（CACM 2009）：<https://doi.org/10.1145/1538788.1538814>；x86-TSO（CACM 2010）：<https://doi.org/10.1145/1785414.1785443>
- seL4（SOSP 2009）：<https://doi.org/10.1145/1743546.1743574>；CertiKOS（OSDI 2016）：<https://www.usenix.org/conference/osdi16/technical-sessions/presentation/gu>；CakeML：<https://cakeml.org/>；Bedrock2：<https://github.com/mit-plv/bedrock2>
- ATS（FroCoS 2005）：<https://doi.org/10.1007/11559306_19>；F*/Low*（ICFP 2017）：<https://people.csail.mit.edu/wangpeng/lowstar-icfp17.pdf>；Verus：<https://verus-lang.github.io/verus/publications-and-projects/>；Creusot（ICFEM 2022）：<https://doi.org/10.1007/978-3-031-17244-1_6>；Prusti：<https://github.com/viperproject/prusti-dev>；Kani：<https://github.com/model-checking/kani>
- Dafny（LPAR 2010）：<https://leino.science/papers/krml203.pdf>；SPARK 回顾（CACM 2024）：<https://doi.org/10.1145/3624728>；Why3：<https://why3.lri.fr/>
- Cayenne（ICFP 1998）：<https://doi.org/10.1145/291251.289451>；Agda：<https://agda.readthedocs.io/>；Idris：<https://www.idris-lang.org/>；Lean：<https://lean-lang.org/>；Coq：<https://coq.inria.fr/>；Nuprl：<https://nuprl.org/>；Liquid Haskell：<https://ucsd-progsys.github.io/liquidhaskell/>
- Cartesian cubical type theory（MSCS 2021）：<https://www.cambridge.org/core/journals/mathematical-structures-in-computer-science/article/syntax-and-models-of-cartesian-cubical-type-theory/01B9E98DF997F0861E4BA13A34B72A7D>；Controlled unfolding：<https://doi.org/10.1017/S0960129525100327>
- MiniRust：<https://github.com/minirust/minirust>；Miri：<https://github.com/rust-lang/miri>；Polonius：<https://github.com/rust-lang/polonius>；Aeneas：<https://github.com/AeneasVerif/aeneas>；cooltt：<https://github.com/RedPRL/cooltt>

> 更完整的逐目录引用见 `research/RELATED_WORK.md`（318 行）与 `research/antt-docs/sources.md`（8 KB）。

---

## 附录 B：本机实测记录与时间线

### B.1 环境与搭建〔实测/记录〕

| 项 | 内容 |
|---|---|
| 宿主 | Windows 11 x86-64，AMD Ryzen 7 9800X3D（16 线程），约 31 GB 内存，约 150 GB 可用磁盘 |
| Docker | Docker Desktop（WSL 2，Linux amd64 容器），引擎版本 29.10.2；`.wslconfig`: `memory=26GB`、`swap=24GB` |
| 网络 | Docker 配置代理 `http://host.docker.internal:7897`（宿主机 Clash）；apt 用清华镜像 |
| 镜像 | `rattle-env`（Ubuntu 24.04；gcc/build-essential/git/curl/tmux/python3/Bazelisk/rustup nightly-2026-08-15 + `x86_64-unknown-linux-musl`） |
| 容器/卷 | `rattle-dev`；命名卷 `rattle-work` → `/workspace`（源码 `/workspace/rattle`）、`rattle-bazel-cache` → `/root/.cache/bazel` |
| 源码 | `anthropics/rattle` main 分支 tarball（2026-12-17 下载），解压至 `/workspace/rattle` |
| 自举驱动 | `/workspace/run_bootstrap.sh`：`cd /workspace/rattle/rattle && ./bootstrap.sh`，日志 `/workspace/bootstrap.log`，退出码 `/workspace/bootstrap.exit` |

### B.2 时间线

| 时间（北京时间，2026-12-21） | 事件 |
|---|---|
| 10:02 左右 | `rattle-dev` 容器启动，自举开始 |
| 10:11:57 UTC 02:11:57Z | `bootstrap.sh` 启动，Stage 0（Cargo 编译 AnTT） |
| 10:13 → 21:33 | **宿主机自动睡眠 11 小时**（期间编译暂停） |
| 21:33 左右 | 唤醒；发现仍在 Stage 0（rustc 编译 antt-cli 等，内存约 4 GB）〔此前对话记录〕 |
| 21:37 | 把插电自动睡眠设为"从不"（`powercfg /change standby-timeout-ac 0`），确认 AC 索引 0 |
| 21:41 左右 | 本会话开始时 Docker Desktop 未运行（容器退出 255，21:42:08 记录），推测与 Orca 会话重启/进程树或 WSL 停机有关；启动 Docker Desktop，容器保留卷；设置 `--restart unless-stopped` |
| 21:42:30 | 重新启动 `/workspace/run_bootstrap.sh`；Stage 0 继承 Cargo 增量，仅用 3 分 38 秒完成（`Finished release profile [optimized] target(s) in 3m 38s`） |
| 21:46 左右 | 进入 **Stage 1**（AnTT 运行"AnTT 写的迷你 Rattle 编译器"）：日志 `Stage 1`、`syntax: 509 batches`、`names: ...`；AnTT 多进程并行，单进程约 100% CPU/0.9 GB RSS |
| 21:50–21:55 | Stage 1 推进：`names: core` → `access/global/alloc/heap/std` → `encoding/stack/mir/memo/walk/pool/parallel/types`；自举未完成，无 `bootstrap.exit` |
| 22:35 左右 | 发现 Docker Desktop 再次停止（推测仍与 Orca 会话/进程树重启有关）：Stage 1 日志停在 `MIR: 2679 batches`，容器随之重启，bootstrap 进程被杀；旧日志保留为 `/workspace/bootstrap.prev.log` |
| 22:36 | 修复：改用 WMI 以脱离 Orca 进程树的方式启动 Docker Desktop；把 `rattle-dev` 重建为带 `/workspace/entrypoint.sh` 的容器（`--restart unless-stopped`，保留两个命名卷），入口脚本在 `bootstrap.exit` 不存在时自动重跑自举（旧日志备份为 `bootstrap.prev.log`），运行完 `sleep infinity`。注意重建容器丢失了原可写层里通过 rustup 安装的 nightly-2026-08-15，入口脚本自动重新下载（约 1 分钟，代理正常），Stage 0 用 6.10s 完成 |
| 22:38 | 自举重新进入 **Stage 1**（`generate.sh` 阶段）；此前 21:46–22:35 的 Stage 1 进度约 50 分钟因容器内进程被杀而需要重做（源码/卷未损坏） |
| 23:42 | Stage 1 已越过 `syntax`/`names`/`MIR`，进入 `assemble.sh` 的 `survey` 阶段递归收集后端所需 item（日志 `survey: 4830 items`），容器内 `assemble.sh` + 多个 `antt` 在跑，CPU 约 170%，内存约 3.4 GiB / 25 GiB；其后还有 `Target`/`Compiled` 证明检查、piece 代码生成与链接；仍无 `bootstrap.exit` |
| 00:01 左右 | Stage 1 完成并产出 `build/stage1/bootstrap`（110 MB）；随后进入 Stage 2 |
| 00:13:57 | **Stage 2 失败，exit 101**：`build_image` 步骤编译 musl Rust 镜像时报 `can't find crate for std` / `x86_64-unknown-linux-musl target may not be installed`。原因：22:36 重建容器时丢失了原可写层的 rustup 工具链，重下只装了 host target，没装 musl target；Stage 0/1 靠缓存未暴露 |
| 00:17 | 自动化触发；已确认并修复：`rustup target add x86_64-unknown-linux-musl`（确认 `libstd` 存在）；把 Stage 1 编译器另存到 `/workspace/stage1-bootstrap-given`；更新入口脚本为 `./bootstrap.sh /workspace/stage1-bootstrap-given`（用给定编译器快速重建 Stage 1–5）；删除旧自动化、新建每 15 分钟检查 `bootstrap.exit` 的自动化 |
| 00:18 | 重新启动 `bootstrap.sh /workspace/stage1-bootstrap-given`；Stage 0 重编 AnTT 后进入 Stage 1–5 |
| **00:44:23** | **自举成功！`EXIT 0`**；日志显示 `Stages 4 and 5 are equal. The compiler is build/rattle`；`build/rattle` 107 MB，SHA-256 `f33002fbf311d44a0c1d4df229dbcbed5bdb06e401a992fb12f615fdc35747e0` |
| 00:48–00:53 | 冒烟测试通过：`echo hello \| bazel run //tests/programs/cat` 首次构建 290.132s（含检查逻辑/标准库/证明），输出 `hello`，退出码 0；`bazel test //tests/runner/stack:stack_test` 5.5s，`PASSED`，退出码 0 |
| 00:53 | 在容器内 tmux 会话 `tests` 后台启动完整测试：`bazel test --define checked=off //...` 与 `bazel test //compiler:proved //compiler:verdicts`；日志/退出码写入 `/workspace/tests-full.log|exit`、`/workspace/tests-proved.log|exit`，完成标记 `/workspace/tests-all.exit`；已设置每 15 分钟检查该标记的自动化（链接条目 1） |
| 01:57:55 | 完整测试第 1 条 `bazel test --define checked=off //...` 结束（耗时 64m14s，退出码 3）：`Executed 4091 out of 4092 tests: 4091 tests pass and 1 fails locally`；唯一失败为 `//tests/runner:check_test`（291.9s）——其中 `aborts`/`aborts_on_another_thread`/`overflows_the_stack` 三个测试在全量并行负载下报 `timed out`（预期是 `panicked`/`ran out of room`） |
| 02:21:50 | 完整测试第 2 条 `bazel test //compiler:proved //compiler:verdicts` 结束（耗时 23m55s，退出码 0）：`Executed 304 out of 307 tests: 307 tests pass.` |
| 02:32 | 单独重跑失败项 `bazel test //tests/runner:check_test --test_output=all --cache_test_results=no`：**PASSED in 14.8s**，退出码 0，输出 `the test runner works`。判断：全量并行负载下 WSL 的 core-dump/信号测试偶发超时（该测试本身会触发 SIGILL/SIGTRAP 并使用 `timeout 60`），非产品失败；重跑通过 |
| 截至本次更新（02:32） | **自举、冒烟、//compiler:proved //compiler:verdicts 全部通过；`//...` 首轮 4091/4092 通过，唯一失败项单独重跑通过**。完整测试日志保存在容器 `/workspace/tests-full.log|exit`、`/workspace/tests-proved.log|exit`、`/workspace/tests-all.exit`；本地副本在 `research/testlogs/` |

### B.3 社区预编译二进制的隔离测试（非官方，仅用于提前验证）

> 2026-12-21 23:15–23:17，在 `rattle-dev` 容器内 `/workspace/prebuilt/` 与 `/workspace/prebuilt-test/` 隔离目录中测试了社区分支 `punnerud/rattle-macos` 的 Pre-release 资产 `stage2-x86_64-linux-2026-12-19`（130 MB 静态 PIE x86-64 Linux ELF，SHA-256 `94eab04dea98b954ae70ff6ef045d3c500146c768eff7264323b5bdd5325187b`，与发布说明一致）。这是**非官方、未审计、unproved** 的二进制，发布说明写明 "Unproved build: no verdict"，不能当作官方验证；测试没有干扰官方源码自举。
>
> 测试结果：
> - `fn main() -> u8 { 42 }` → 编译成功，运行退出码 42；
> - `larger(3, 7)`（函数 + `if` + `<`）→ 退出码 7；
> - 用该二进制 + 仓库源码中的标准库（core/os/access/heap/global/alloc/std，`--unproved`）编译 `tests/first_programs/fraction_arithmetic` → 输出与 `expected.txt` 完全一致（`diff` 通过）；
> - 同样方式编译 `tests/first_programs/bank` → 输出与 `expected.txt` 一致；编译 `tests/programs/cat` → `echo hello | ./cat` 输出 `hello`；
> - 没有测试 `theorem`/`verdict`（证明/verdict 链需要 AnTT 与逻辑，仍待官方自举完成后测试）。
>
> 另外用 Stage 0 构建出的官方 AnTT（`build/cargo/release/antt`）在临时 AnTT 项目里检查了 `Bag` 示例：正确证明 0.24 秒通过（3 declarations admitted, 0 rejected）；故意把 `sum (7 ∷ 8 ∷ 9 ∷ []) ≡ 24` 改成 `≡ 25` 后被拒绝，错误为 `TypeMismatch: expected Path ℕ 24 25 ... found Path ℕ 24 24`（exit 1）。这能提前演示"证明助手检查/拒绝证明"，但仍不是 Rattle 的 contract/spec/verdict 链路。

### B.4 已验证/未验证清单

| 项目 | 状态 |
|---|---|
| Docker 镜像/容器/卷/源码/工具链可用 | 是〔实测〕 |
| 自举 Stage 0（Cargo 构建 AnTT） | 是（3m38s）〔实测〕 |
| 自举 Stage 1–5 | **完成（EXIT 0，00:44:23；Stage 4/5 逐字节一致，`build/rattle` 107 MB，sha256 `f33002fb…47e0`）**〔实测〕 |
| `echo hello \| bazel run //tests/programs/cat`、`bazel test //tests/runner/stack:stack_test` | **通过**：cat 首次 290.132s，输出 `hello`，rc=0；stack_test 5.5s PASSED，rc=0〔实测〕 |
| `bazel test --define checked=off //...` | 首轮 **4091/4092 通过**（64m14s，退出码 3）；唯一失败 `//tests/runner:check_test` 因并行负载下 3 个信号测试超时，单独重跑 **PASSED in 14.8s**（退出码 0）〔实测〕 |
| `bazel test //compiler:proved //compiler:verdicts` | **通过**（23m55s，退出码 0）：`307 tests pass`（304 executed + 3 cached）〔实测〕 |
| 社区预编译二进制（非官方）编译运行 hello/larger/fraction_arithmetic/bank/cat | 是（unproved；见 B.3）〔实测〕 |
| 本机运行 exprc/zlib/ray tracer（官方构建） | **未跑**（官方自举产物已就绪，可后续演示） |
| 自举过程中修改源码 | 无；遵循"不要在验证期间改文件" |
| macOS 社区移植版 proved 构建（`mylib::next(41)`） | 是（社区移植；首次证明 927.4 s；缓存后 27.4 s / 清空构建目录重跑 46.0 s；verdict holds；运行退出 42；见 B.5）〔实测-macOS〕 |
| macOS 社区移植版拒绝演示（`mylib::next(42)`） | 是（`grind_qf` 失败、`rattle-prove` exit 1、`build.sh` exit 5、不生成可执行文件；见 B.5）〔实测-macOS〕 |
| macOS 社区移植版 proved 调用 Rust/C 的程序 | **未支持/未测**（该移植说明：aarch64-macos 暂不支持外来代码证明） |

> 自举、冒烟与测试已有真实结果（见上表）。报告正文其余部分的"本机尚未完成/在 Stage 1"表述指的是写作时（22:38/23:42）的状态，以本附录最新记录为准。

### B.5 macOS 社区移植版实测（Apple Silicon，2026-12-21 晚）〔实测-macOS〕

> B.1–B.4 是在 Windows + Docker 里对**官方源码**的实测。与此同时，在一台 Apple Silicon Mac 上（Apple M2 Pro，arm64，10 核，16 GB，macOS 26.6.2）用社区移植版 `punnerud/rattle-macos`（release `rattle-native-aarch64-macos-2026-12-20`，编译器 sha256 `5b3a72f703b4e45b`）跑通了**完整的 Rattle proved 构建与拒绝演示**。这是**非官方、社区维护**的移植：`rattle-prove` 证明的是程序 MIR，ARM64 代码生成器/链接器/运行时仍是 trusted；它不能替代官方 x86-64 Linux 自举与测试，但足以在真实环境中验证 contract → theorem → typing → verdict 的闭环。

**安装方式**：Homebrew（`brew install punnerud/rattle/rattle-macos`）因本机沙盒无法写 `/opt/homebrew` 未使用；改为下载 release 的 `rattle-aarch64-macos` 与 `rattle-lib-aarch64-macos.tar.gz`（`SHA256SUMS` 校验通过）解压到本地 prefix，并 clone `punnerud/rattle-macos` 源码使用其中的 `rattle/tools/rattle-mac/build.sh` 与 `rattle/tools/prove/rattle-prove`。

**环境坑**：本机 PATH 中 Homebrew LLVM 的 `clang` 排在 `/usr/bin/clang` 前面，`rattle-prove` 编译运行时 `shim.c` 时报 `fatal error: 'dirent.h' file not found`；把指向 `/usr/bin` 的 `clang`/`cc` shim 目录放到 PATH 最前后恢复正常。

**示例程序**（取自仓库 `rattle/tools/arm64-port/M4.3/crates`）：

```rust
// mylib/src/lib.rt
#![total]
pub fn next(n: u8) -> u8 requires { n < 42 } ensures { result ≤ 42 } { n + 1 }
// app/src/main.rt
#![total]
fn main() -> u8 { mylib::next(41) }
```

| 演示 | 命令 | 实测结果 |
|---|---|---|
| Hello world（unproved） | `build.sh hello.crates -o hello && ./hello` | 构建约 2.3 s，输出 `Hello, world!` |
| 契约程序证明通过 | `build.sh app.crates --prove -o next` | `phase prove 27.4 s`（复用构建目录）或 46.0 s（清空 `next.build` 重跑），`rattle-prove exit 0`，`the verdict holds`，生成 `next.mir` 与 `objects.tsv`；`./next` 退出码 **42** |
| 违反契约被拒绝 | 把 `next(41)` 改成 `next(42)` 后重新 `--prove` | `rattle-prove exit 1`：`grind_qf` 报 `main-next-requires` 目标失败；`build.sh` 退出码 **5**，**未生成**可执行文件（清空构建目录重跑 `phase prove 34.0 s`） |
| proved hello + shim 日志 | `build.sh rattle/tests/rattle-mac/prove-io.crates --prove -o hi` 后 `RATTLE_SHIM_LOG=2 ./hi` | 构建 30.0 s，输出 `Hello, world!`；shim 日志 `rattle-shim: write(0x1, 0x115c27e90, 0xe, 0x110728260, 0x1001, 0x1001) = 14` |

**时间与缓存**：首次 `--prove` 需先证明 logic 与整个 `std` 标准库，实测 **927.4 秒（约 15.5 分钟，10 线程）**，证明缓存 6.7 GB；缓存之后同命令约 **27–47 秒**（复用上次构建目录 27.4 s，清空构建目录重跑 46.0 s；拒绝演示清空后重跑 34.0 s）。以上为重复执行确认过的结果（2026-12-22 00:15）。拒绝演示的关键输出：

```text
error: change the statement, or bring in a hypothesis that rules out the values shown — `grind_qf`: the goal does not follow.
 --> .../demo/reject/app/proofs/Lib.antt:5:28
  |
5 | main-next-requires known = grind_qf
  |                            ^^^^^^^^
      The hypotheses hold, and the goal fails, where it asks for `next-requires-as-written {𝓁} record {} known.this-call 42`, at `known.this-call.lock_limit` = `4294967296`

found 1 error
rattle-prove: the theorem step of app failed (exit 1)
```

**限制提醒**：该移植只支持 arm64 macOS；proved 程序若调用 Rust/C 外部代码尚不能 `--prove`；proof 检查对象是 MIR，backend/linker/runtime 仍是 trusted；927 秒 / 27–47 秒是本机实测耗时，不是官方性能数据，也不代表官方自举已完成。

**配套小游戏项目（Sokoban，普通 Rattle）**：此外新建了 `examples/09_sokoban/` 工程（**普通 Rattle，非 Rust 方言**；`src/main.rt` + `specs/Lib.antt` + `proofs/Lib.antt` + `BUILD.bazel` + 清单 `sokoban.crates`）：一个终端推箱子小游戏，5 个关卡、撤销/重开、上下关切换、方向键与控制键、彩色终端渲染。它使用线性类型、`#[derive(Drop)]`/`#[derive(Copy)]`、`#[unconfined]` 输出函数；改进后为 `State`/`Game` 实现了 `Model`（`specs.StateView`/`specs.GameView`），契约覆盖 `dec`（`specs.Decrements`）、`parse`（初始计数为 0）、`try_move`/`Game::attempt`/`Game::undo`（失败时状态不变）、`Game::reset`/`Game::load`（计数清零），并使用 `#[total]`/`#[never_panics]` 与受检算术/`saturating_add`（已完全移除 `wrapping_*`；`dec` 仍用 `grind_qf` 手写证明，其余目标由 `proofs/Lib.antt` 的默认 tactic 关闭）。官方 Linux Rattle 下 `bazel build`（含 theorem/verdict）已通过；`reject-demo.log` 记录把 `dec` 改成 `Some(n - 2)` 后的拒绝（`dec-overflow_sub-result` 要求 `2 ≤ n`、`dec-returns` 要求 `n - 2 ≡ n - 1`，exit 1 且不生成可执行文件）；`playthrough.log`/`interaction.log` 记录 5 关通关（1/6/10/10/28 步）、方向键、阻挡、撤销/重开/换关等交互。macOS 社区移植版 `--prove` 也可运行（`phase prove 26.5 s`，改错 exit 5，见附录 B.5）。源码与说明见 `examples/09_sokoban/`。

---

## 附录 C：配套示例与视频讲稿

| 文件 | 内容 |
|---|---|
| [`examples/README.md`](examples/README.md) | 视频/报告配套示例索引：来源、性质、用途、验证状态、运行命令与限制 |
| `examples/01_rust_dialect_fraction_arithmetic/` | 完整可运行 Rust 方言示例（`#![dialect(Rust)]`，含 `BUILD.bazel` 与期望输出 `expected.txt`） |
| `examples/02_max_contract/crate_a/` | `tests/programs/separate/a` 完整 crate（`max`、`best`、`Tally`、`async`、`specs/`、`proofs/`） |
| `examples/03_even_contract/even.rt` | `ghost` 不变量 + `Model` 文档示例 |
| `examples/04_exprc_reference/` | `exprc` 的 `assembler.rt`、`Compile.antt`、`Invariants.antt` 参考片段 |
| `examples/05_antt_bag/bag.antt` | AnTT 高阶归纳类型 `Bag` 示例 |
| `examples/06_unsafe_operations/` | `tests/programs/operations` 的 unsafe 代码与分离逻辑证明 |
| `examples/07_vec_at/vec_at.rt` | `Vec::at` 契约片段 |
| [`examples/09_sokoban/`](examples/09_sokoban/) | 本报告配套原创**普通 Rattle** 小游戏：终端推箱子，5 关；`Model` + 契约 + `#[total]`/`#[never_panics]` + 受检算术 + `specs/`/`proofs/`，官方 Linux Bazel theorem/verdict 通过；含拒绝/通关/交互日志 |
| [`video-script-zh.md`](video-script-zh.md) | 15–18 分钟视频分镜/口播提示/代码演示清单/风险检查表 |

> 所有示例均标注"来源 + 验证状态"；`01`、`02`、`04`、`06` 来自仓库已有测试/示例（`01/02/06` 是完整测试 crate/程序，`04` 是示例片段），`03/05/07` 是官方文档片段。**官方自举已完成**（00:44 EXIT 0，冒烟与测试结果见附录 B）；录制逐项示例时以 `examples/README.md` 的实际运行输出为准。附录 B.5 的 macOS 社区移植版 proved 构建/拒绝演示已在另一台 Apple Silicon Mac 上实际跑通（须注明社区移植、证明对象为 MIR）。
