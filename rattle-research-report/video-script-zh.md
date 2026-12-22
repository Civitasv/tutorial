# Rattle 视频讲稿与分镜（15–18 分钟）

> 配套主报告：[`rattle-report-zh.md`](rattle-report-zh.md)；配套代码：[`examples/README.md`](examples/README.md)。
>
> **制作原则**：
> 1. 主线是"**Rust 的壳、契约的心、从规格到 x86 机器码的证明链**"，不是"Anthropic 出了个新语言要取代 Rust"。
> 2. 所有性能数字（10× debug、<100ms 增量、LLVM O3 竞争、zlib 1.5×、ray tracer 0.9–1.0× Embree）都必须说"**官方目标 / 官方初步结果，未独立复现**"。
> 3. **不要伪造运行画面**。本机 Windows Docker 官方自举已于 **2026-12-22 00:44 成功完成**（`EXIT 0`，Stage 4/5 逐字节一致，`build/rattle` 107 MB）；README 冒烟 `cat`、`stack_test` 通过；`bazel test //compiler:proved //compiler:verdicts` 307 tests pass；`bazel test --define checked=off //...` 首轮 4091/4092 通过，唯一 `//tests/runner:check_test` 并行超时后单独重跑 14.8s PASSED。用真实终端输出替换 `[待实测]`；`bazel run //tests/programs/separate/a` 等证明演示现在可以真实录制（仍需以录制时实际输出为准）。此外，**已有一组在 Apple Silicon Mac 上实测跑通的社区移植版（`punnerud/rattle-macos`）proved 构建/拒绝演示可直接录屏**（见主报告附录 B.5 与本稿第三节 A0），但画面/口播须注明"社区移植版、非官方、证明检查 MIR、ARM64 后端/链接器/运行时 trusted"。
> 4. 最值得录的真实画面：**验证器拒绝**、`.dev` 增量 vs 完整构建、exprc/zlib 可执行文件实际输出。
> 5. 项目是 research preview、不维护、不接受贡献、未安全审计、不得用于生产；视频里要明确讲。

---

## 一、总览时间轴

| 时间 | 章节 | 核心信息 | 画面/演示 | 真实运行需求 |
|---|---|---|---|---|
| 0:00–1:00 | 开场钩子 | 一个程序，契约证明生成的 x86 程序打印的正好是解释器结果 | exprc CLI 输出 `-21`；分屏展示一行契约与可执行文件 | 若已构建：真实运行；否则标注预录/仓库 README |
| 1:00–2:40 | 问题与定位 | 测试只覆盖有限输入；Rust 安全≠正确；LLM 写代码时代的验收标准；Rattle 三件套 | 架构图：Rattle → AnTT → x86/Linux 模型；research preview 标签 | 不需要 |
| 2:40–5:40 | 语法与核心概念 | Rust 风格；线性类型；运算符即证明义务；契约；证明=填 record；AnTT 速览 | `fraction_arithmetic`、`max`、`Even`、`Vec::at` 代码；可信基图 | 可选（`.dev`/构建输出） |
| 5:40–8:40 | 代码演示：证明与拒绝 | 契约通过 → 改错一行 → 验证器拒绝；契约也可能骗人 | 终端：`bazel build //tests/programs/separate/a`（或 `max` crate）；改错函数体/删 `ensures`；open goal 输出；`Some LIMIT` 陷阱图；或已实测的 macOS 社区移植版 `--prove` 画面（附录 B.5） | **强烈建议真实运行** |
| 8:40–11:10 | 大示例与性能 | exprc 顶层定理；zlib 三实现同一契约+AVX-512 验证；ray tracer 从渲染方程到 SIMD/线程；Mathlib/GRH | 三角色图；zlib/ray tracer 官方图（标注 preliminary）；`echo hello | compress | decompress` | 可选；性能图注明来源 |
| 11:10–12:40 | 历史与谱系 | 零件都有60年先驱；完整组合新；为什么以前没有/为什么现在 | 时间线/影响关系图；Verus/F*/ATS/Lean 等定位 | 不需要 |
| 12:40–14:40 | 局限与风险 | 前端未证明、AnTT 新、模型测试非证明、FFI 公理、资源/侧信道不保证、不维护/未审计 | 红黄绿灯表；可信基/不保证两栏；AnTT 数字 | 可展示 `NAME.verdict.axioms`（若已构建） |
| 14:40–16:30 | 结论与行动 | 谁关注/谁别碰；如何试；为什么值得关注但不要上生产 | 决策树；`GUIDE`/`THREAT_MODEL`/`skills` 链接；本机自举真实状态 | 若展示本机状态必须真实 |
| 16:30–18:00 | 可选 Q&A/彩蛋 | 快速回答 FAQ（Rust？cargo？性能？生产？） | 字幕/图表 | 不需要 |

---

## 二、逐段口播稿（可直接念，约 16 分钟）

### 0:00–1:00　开场：让编译器来证明

> 大家好。今天聊一个挺疯狂的项目：Anthropic 在 2026 年 12 月开源的编程语言 **Rattle**。
>
> 先看一个画面：左边是 Rattle 的一个函数契约，写着"生成的可执行文件打印出来的东西，恰好等于解释器算出的结果"；右边是它编译出来的 x86 程序，运行之后打印 `-21`。也就是说，**不只是"这个程序没崩溃"，而是从数学上证明：这段机器码在 Linux 上跑起来，结果就是对的。**
>
> 这是不是听起来像科幻？它是真的开源仓库，叫 `anthropics/rattle`，Apache-2.0。但它同时挂着一个非常重要的标签：**Research preview，研究预览版，不维护、不接受贡献、没有经过安全审计，不能用于生产。**
>
> 这期视频，我们就把这门语言讲透：它的语法是什么、核心设计是什么、为什么能提高代码准确性、它的设计灵感来自哪里、为什么以前没有这样的语言——以及它到底有哪些坑。

**画面提示**：左边放 `exprc` 的 `compile` 契约（`ensures { Prints result (twin.interpret expr) }`），右边放终端 `-21`（或 README 里的示例说明）。角标打上 "research preview / 官方示例（未独立复现）"。

---

### 1:00–2:40　问题与定位

> 先说为什么要做这玩意儿。
>
> 我们平时保证代码正确靠什么？测试、fuzz、代码审查、类型系统、运行时检查。测试很重要，但它只能覆盖你测到的输入；更麻烦的是，如果写代码的是 AI，它特别擅长"让测试变绿"——写死边界、弱化断言、过拟合样例。Anthropic 自己就讲过，他们把 API 从 Python 重写成 Rust 时，AI 生成的代码里出现过上百处被弱化的断言。
>
> Rust 已经做了一件大事：通过所有权、借用、生命周期，在编译期排除了内存安全和数据竞争的一大部分问题。但 Rust 的 safe 代码仍然可能：整数溢出回绕、数组越界 panic、死锁、逻辑错误、违反业务不变量——而且 `unsafe` 块和底层并发，Rust 类型系统本身证明不了。
>
> Anthropic 的赌注是：**当 LLM 写大多数代码时，形式化验证会成为让软件正确且安全的关键技术。** 所以他们做了 Rattle，一套三件套：
>
> 1. **Rattle**：类 Rust 的依赖类型系统编程语言，带契约、线性类型、自研编译器、标准库和程序逻辑；
> 2. **AnTT**：一个依赖类型证明助手，类似 Agda/Lean，但专门为大型、主要由 AI agent 编写的验证项目设计；
> 3. **x86-model**：x86-64 处理器和 Linux 用户态的形式模型，Lean 版本还能真的启动 Linux、跑 GCC、Python、Java、nginx 甚至 Doom。
>
> 它的官方目标有三个：正确性（端到端到机器码）、快编译（目标比 Rust debug 快 10 倍、增量小于 100 毫秒）、快二进制（O3 后端目标对标 LLVM O3）。注意——**这些是目标，不都是已复现的数据**，后面我们会仔细区分。

**画面提示**：三件套卡片图；右边 research preview 警告；"安全 ≠ 正确"对比条。

---

### 2:40–5:40　语法与核心概念

> 语法上，Rattle 会让你觉得眼熟——它就是 Rust 的样子：`fn`、`let`、`struct`、`enum`、`match`、`impl`、`trait`、泛型、闭包、`async`、`unsafe`，连 `println!`、`Vec`、`Option`、`Result` 都差不多。
>
> 甚至有一个 **Rust 方言**：写 `#![dialect(Rust)]` 或者用 `.rs` 文件，你写的就是普通 Rust 风格代码，不用写任何契约和证明，也能得到一个"内存安全"的判决。我们看一个真实测试程序 `fraction_arithmetic`——分数运算，里面有 `struct`、`impl`、`Display`、运算符重载、`assert!`、`f64`，完全就是 Rust 的样子；它在仓库里被验证为内存安全。但注意：这个判决只说明"安全"，程序仍然可能 panic、死循环、或者算错。
>
> 那 Rattle 自己的写法有什么不同？四个关键词：
>
> **第一，默认线性类型。** 在 Rust 里，一个值可以自由地离开作用域（被丢弃），这叫仿射类型；在 Rattle 里，默认是线性的：**一个值必须恰好被消费一次**，想让它离开作用域，必须显式 `#[derive(Drop)]` 或者它是 `Copy`。这让你能表达"这个锁必须释放、这个句柄必须关闭、这个 future 必须被处理"。
>
> **第二，运算符即证明义务。** 在默认 Rattle 里，`a + b`、`a - b`、`a * b`、除法、移位、`a[i]`、切片、`as` 转换、浮点算术——**都不做运行时检查**，而是每一个都生成一个证明义务：你得证明不溢出、除数不为零、下标在界内、值放得下、结果不是 NaN。想回绕？显式写 `wrapping_add`；想允许 NaN？用 `MaybeNan`。所以 Rattle 生成的代码既没有这些运行时检查，也不是靠优化器碰运气去掉的——是证明之后本来就不需要。
>
> 看两个例子。第一个 `max`：`#[total]` 表示不 panic 且终止，`ensures { result ≡ specs.larger x y }` 表示返回值等于两个输入中较大者；下面 `specs/Lib.antt` 定义 `larger`，`proofs/Lib.antt` 里就是填一个记录，在 `if` 的两个分支里用 `grind_qf` 关闭目标。第二个 `Vec::at`：`requires { index < length self.now }` 要求每个调用者证明下标在界内，函数体直接用 `unsafe` 裸指针偏移——**没有边界检查**，而且 `ensures` 还证明返回的是第 `index` 个元素。那个 `unsafe` 也要证明，不是跳过验证。
>
> **第三，契约和类型不变量。** 除了 `requires`/`ensures`，还可以给类型加 `ghost` 字段，相当于类型不变量。比如这个 `Even` 结构体：`n: u8`，加一个只在证明里存在的 `ghost even: { n % 2 ≡ 0 }`；构造或修改它的人必须证明是偶数，拿到它的人可以假设是偶数。再加 `impl Model`，把 `Even` 在契约里看成一个自然数，于是 `new` 可以直接写 `ensures { result ≡ 0 }`。注意 `ghost` 字段运行时不占空间。
>
> **第四，证明是给 AnTT 的。** 契约子句不运行，它是数学命题，用 AnTT 写。AnTT 是依赖类型证明助手，支持高阶归纳类型、路径、univalence；它的 tactic 是"项"，没有 Lean 那种可变 goal state；定义默认不透明，要显式 `unfolding` 才展开，这让缓存和增量检查很稳定。`?` 可以留空洞看目标，`{! e !}` 可以探测候选证明。你不需要第一天就会写 AnTT 证明——常规义务由借用检查器和默认 tactic 处理，剩下的才手写；但想真正验证功能正确性，AnTT 是要学的。
>
> 最后，哪些东西是**被信任**的？这是理解 Rattle 的关键：它的证明是**关于 MIR**（编译器中间表示）的；从 Rust 风格源码降到 MIR 的前端**没有被证明**；最终那个 `rattle` 编译器二进制本身也没有被验证（它静态链接了未验证的 AnTT 和 musl）。被信任的还包括 AnTT 内核/elaborator/缓存、MIR 语义和程序逻辑定义、x86/Linux 模型、驱动的构建脚本。借用检查器和证明生成器反而不被信任——因为它们生成的东西都要过 AnTT 内核检查。

**画面提示**：代码卡片逐段高亮；`Even` 的 `ghost` 字段用虚线框表示"只存在于证明中"；可信基图用绿色（已证）和红色（trusted）标出：前端红、AnTT 红、MIR 语义/逻辑/定理陈述红、x86/Linux 模型红、驱动/二进制红、借用检查器/证明生成器绿（不信任其输出）。

---

### 5:40–8:40　代码演示：证明与拒绝（最有冲击力）

> 光说不够，我们看验证器怎么工作。最理想的情况是这里有一段真实终端：先构建一个带契约的程序，通过；然后故意改坏一行，看它怎么拒绝。
>
> （演示 A：`max` / `tests/programs/separate/a`）
> 先完整构建：`bazel build //tests/programs/separate/a`。构建会验证整个 crate 的证明。
> 然后我们把 `max` 函数体里的 `if x < y { y } else { x }` 改成别的东西，比如直接返回 `x`，或者把 `ensures` 删掉——重新构建，验证器应该会打印未闭合目标并失败。它不会生成可执行文件。这就是"契约不是注释，是构建必须满足的条件"。
>
> （演示 B：`Some LIMIT` 陷阱）
> 但更重要的是：**验证器只保证程序满足你写的契约，不保证契约表达了你的意思。** 仓库的威胁模型里列了一堆不会给你警告的坑。比如在契约模式里写 `Some LIMIT`——你以为你在匹配常量 `LIMIT`，实际上 `LIMIT` 是一个新绑定的变量，匹配任意 `Some`！要写 `Some types.LIMIT`。类似地，带后缀的字面量、没导入的构造器、没有空格的运算符 `x∷[]`，都会变成变量绑定；`--` 是 AnTT 注释；`^` 是幂、`-` 会截断到 0、除零给 0。
>
> 所以：**验证器很严格，但规格需要人审。** 仓库的 Rattle skill 明确要求 AI 不能靠弱化契约、加强 `requires`、加 `proved = False` 来骗过构建；测试时也要故意改坏函数体，确认构建真的拒绝。
>
> 还有一点：`--unproved` 和 `proved = False` 可以跳过证明，但那是**没有任何保证**的构建，连安全代码都可能破坏内存；`.dev` 模式只做增量检查、不给出最终 verdict。最终必须完整 `bazel build` 退出 0 才算数。视频里我们要把"能跑"和"已验证"分开说。

**画面提示**：终端分屏或录屏；成功时显示退出码 0 / 失败时显示 `error` 与 open goal；右侧小窗放"契约 ≠ 意图"提示。

> **现在官方自举已完成**（00:44 EXIT 0，`build/rattle` 已生成，冒烟 `cat`/`stack_test` 通过）：优先用官方构建真实录制 `bazel build //tests/programs/separate/a` 的"通过→改错→拒绝"演示（以录制时实际输出为准）。如果想展示已验证跑通的契约拒绝，也可用 macOS 社区移植版录屏（见下方 A0 与主报告附录 B.5）：`mylib::next(41)` proved 构建通过并运行退出 42；把调用改成 `next(42)` 后证明失败（`grind_qf` 点名 `main-next-requires`）、`build.sh` exit 5、不生成可执行文件。口播必须说明这是社区移植版、非 Anthropic 官方产物、proof 检查的是 MIR，不能当成官方 Linux 自举/官方测试结果。**不要伪造终端输出。**

---

### 8:40–11:10　大示例与性能：可行性证据

> 有人可能会问：这些是不是只能写玩具？Rattle 仓库放了几个大示例，都是经过验证的。
>
> **第一个，exprc：一个验证过的编译器。** 它把一个小表达式语言编译成 x86-64 Linux 可执行文件。它的规格是一个用普通 Rattle 写的解释器 `eval`；顶层契约说：生成的程序在 Linux 上加载运行后，打印的正好是 `interpret expr` 的结果，并且除了写标准输出和退出外不做别的。`#![total]` 还证明它终止、不 panic。证明按编译器的几个 pass 分解：`evaluate` 负责在 `rax` 留下值，`link` 负责包成打印值的可执行文件，底层的 `encode` 证明每个处理器按模型解码出发出的字节。它的 CLI 驱动只有内存安全、没有功能契约；读这个定理只需要读 `src/lib.rt`、`src/expr.rt`、`specs/Process.antt` 和通用威胁模型。
>
> **第二个，zlib：三种实现、同一份规格。** 约 500 行的参考编解码器作为规格，三种实现——lean-zip 算法、更快的算法、更快算法加手写 AVX-512 内联汇编——都证明满足同一份约 500 行的规格。对，连内联汇编的机器码和 Rattle body 都被证明等于规格。调用者只看契约，切换实现只改 `BUILD.bazel`。官方初步基准说整文件解压大约比 libdeflate 快 1.5 倍——注意，是 preliminary，在单颗 Zen 5 上调优，42 个 held-out 文件，而且缺 streaming 和 preset dictionary，不能当作独立评测。
>
> **第三个，ray tracer：从渲染方程到 SIMD 和线程。** 它有 170 行 AnTT 规格：先把渲染方程形式化，再用实数上的非确定性 path tracer 作为规格，允许 float/SIMD/线程实现有四类误差（ε 几何容差、采样模式、随机扰动、输出取整）。两条定理：规格的期望值收敛到渲染方程的唯一解；实现的结果属于可接受图像集合。`fast` 实现用了 AVX2、BVH、多线程、wavefront 调度、AoSoA 布局、内联 AVX2/AVX-512 kernel，全部对同一规格验证；证明还排除了数据竞争和死锁。有意思的是，形式化过程还发现 demo 场景里的 z-fighting 等问题。官方初步基准说大场景耗时在 Embree 的 0.9–1.0 倍，小场景 1.2–1.6 倍；但这是较早版本编译器测的，benchmark 不在仓库里。
>
> **第四个，AnTT 的规模展示**：它把几乎整个 Lean Mathlib 翻译成 AnTT 库，检查了超过 23 万条定理；还把一篇基于 Levent Alpöge 与 Claude 的广义黎曼猜想证明翻译成 1.4 GB AnTT 证明项并检查——注意，未经同行评审。这些数字都是官方 preliminary，但足以说明"检查器能扛大规模"不是空话。
>
> 性能方面再强调一次：官方目标是 debug 比 Rust 快 10 倍、增量小于 100 毫秒、O3 对标 LLVM O3，但我在文档里没有找到公开的实测数据表；zlib/光线追踪是官方初步结果、没有独立复现。目前自举本身就要 4–6 小时（12 核、32 GiB），全量测试还要 90 多加 45 分钟。**性能和生产力仍然是 Rattle 最大的问号。**

**画面提示**：exprc 流程图（`evaluate` + `link` + `encode` → `Prints` → x86 模型）；zlib 三角色图（三种实现 → 同一规格）；ray tracer 三层规格图（渲染方程 → picture → render）；性能图表标注"官方 preliminary"。

---

### 11:10–12:40　历史与谱系：不是从石头里蹦出来的

> 听到这你可能觉得：这不就是"Rust + 证明助手"吗？以前没人想过吗？
>
> 想过，而且想了六十多年。Rattle 的每个零件几乎都能找到祖先：
>
> - **契约式设计 / Hoare 逻辑**：1960 年代 Floyd、Hoare、Dijkstra 就用前置/后置条件证明程序；Eiffel 把 Design by Contract 带进 OO，Dafny、SPARK/Ada、Why3 把它自动化。
> - **依赖类型 / 证明助手**：Martin-Löf、Nuprl、Coq、Agda、Idris、Lean、F*、ATS。AnTT 最直接受 Agda、cooltt、redtt、cubical Agda、Lean/Mathlib 影响；它实现了 Cartesian cubical type theory、高阶归纳类型和 univalence。
> - **Rust 式所有权 + 程序逻辑**：Rust 本身 2015 年才 1.0；而"形式化证明 Rust 式所有权/借用/unsafe/并发/弱内存"要等 Iris（2015）、RustBelt（2018）、RustBelt Meets Relaxed Memory（2020）、RustHornBelt（2022）、RefinedRust（2024）、Nola（2025）。Rattle 的 `logic/` 就是这一系的工程化。
> - **MIR 语义**：MiniRust、Miri、Interaction Trees、Choice Trees、VIP。
> - **验证编译**：CompCert（2009）证明 C 编译器语义保持；Concurrent CompCert、Cho 等（2022）处理并发弱内存；x86-TSO（2010）；可执行的 x86/Linux 模型来自 Lean/AnTT 的大量工程。
> - **验证系统/语言**：Verus、Creusot、Prusti、Kani、F*/Low*、ATS、Dafny、SPARK、CompCert、CakeML、seL4、CertiKOS、Bedrock2。
>
> 那"以前有没有这种语言"？**思想上先驱很多；工程上，把"Rust 式通用系统语言 + 依赖类型证明助手 + RustBelt 系逻辑 + 有语义的 MIR + 到机器码的验证后端 + 可执行 x86/Linux 模型 + 自举 + 面向 AI agent"完整组合并公开，以前没有。** 最接近的是 Verus/Creusot（Rust 里的验证，但依赖 SMT、只到 MIR/LLVM）、F*/Low*（依赖类型 + 低层 C，但提取到 C，不是端到端机器码）、ATS（依赖/线性类型 + C，但生态小、无验证后端）、Dafny/SPARK（自动验证语言，但非低层系统语言）。
>
> 为什么以前没有？几个原因叠加：
> 1. **技术还没成熟**：Rust 式所有权+弱内存的程序逻辑直到 2018–2025 才成型；依赖类型检查的规模化、缓存、可预测求解、自动化也要靠 AnTT 这类新工程；能跑 Linux 的可执行 x86 模型出现得晚。
> 2. **自动化不够**：没有 LLM 辅助证明之前，写证明的人力成本太高；SMT 对并发/高阶/递归定义又力不从心；Kani 那类有界模型检查也只能查有界情况。
> 3. **生态与经济学**：库、包管理、工具链、调试、FFI 都要重建；验证成本高、专家稀缺；工业界只在安全关键领域投入；学术奖励原型/论文，工程化常停在实验室。以前那些 verified systems 往往是特定编译器/内核/密码库/Coq DSL，不是"带内置契约的通用系统语言"，性能/生态也难兼顾。
>
> 为什么是 2026？因为几条线正好同时成熟：Rust 生态、Iris/RustBelt 系逻辑、AnTT 的 cubical/缓存/并行/面向 agent 设计、可执行 x86/Linux 模型、AI 证明代理（Mathlib 23 万定理、GRH 翻译检查），再加上 Anthropic 的资源与愿景。Rattle 是这些积累的一次"系统集成式创新"。

**画面提示**：时间线（1949 Hoare → 1990s Coq/Agda → 2015 Rust/Iris → 2018 RustBelt → 2024 RefinedRust → 2025 Nola → 2026 Rattle）；"影响关系"图；对比卡片（Verus/F*/ATS/Dafny/SPARK vs Rattle）。

---

### 12:40–14:40　局限与风险：必须讲清楚

> 看到这，你可能觉得 Rattle 已经无敌了。但这一章非常重要——**它的局限和它的设计一样值得看**。
>
> 首先，它是 **research preview**：不维护、不接受贡献、未做安全审计，官方明确说不要用于部署，也不要用来验证不可信或恶意代码。文档自己列了 10 条 open questions（效应系统、契约可读性、资源 abort 自由、liveness/constant-time、FFI、kernel、多目标、分布式、增量采用、包管理），逻辑本身也"可能还会变"。
>
> 第二，**"证明了"是有条件的**：
> - **证明是关于 MIR 的，不是关于你写的源码的。** 源码到 MIR 的前端没有被证明；仓库承认前端会静默错编，AI 审计发现了大约 40 个前端 bug。刚开源还有人扒出三个解析器边界 bug——这并不违反威胁模型，因为前端本来就在可信基里；但它说明"规范符合意图"是验证器管不了的。
> - **AnTT 非常新**：三个月大的项目，主内核和 elaborator 只有几天到几周的攻击历史；作者自己公开记录了 591 个 wrong yes、31 次错误陈述被接受、8 个 open；主内核被发现过 4 个能证明 `⊥` 的漏洞，已修复；缓存被作者称为"最弱的部分"；慢内核的 Lean 元定理未发表、不覆盖主内核；LEM/choice 与 AnTT 的相容性只是"预期"而非定理。没有人逐行审阅过主内核。
> - **最终 `rattle` 可执行文件没有经过验证**——它静态链接未验证的 AnTT 和 musl；自举 stage 1 的定理还假设参考前端的 MIR 永不 fault。
> - **x86/Linux 模型与真实系统一致是测试，不是证明**；模型已知漏掉一些罕见执行；一堆环境假设不运行时检查（无 debugger、不写 `/proc`、无 seccomp 阻拦等）。
> - **FFI**：外来函数的契约会变成公理，一条假公理可以让整个证明（包括内存安全）作废；带 FFI 的程序只验证到 MIR。
> - **规格可能错/弱/误导**：`Some LIMIT` 只是冰山一角；还有可变常量、隐藏字段、按位置参数、存在量词忽略不变量等。
> - **资源耗尽、时间/内存上界、侧信道、liveness、文件最终内容、分布式**都不在保证里。最反直觉的是：**连"立刻栈溢出"的程序都能满足任何契约**——文档举了个例子，一个立刻 OOM 的函数满足任意 `ensures`，所以 verdict 通过不代表程序能跑出结果。
> - 只支持 x86-64 Linux（无 glibc）、没有包管理/过程宏/完整调试信息；标准库很多方法只有安全证明、没有功能契约；一些安全代码还生成不了证明。
>
> 最后，性能目标——10 倍 debug 编译、100ms 增量、O3 对标 LLVM——目前没有看到公开实测表；zlib/ray tracer 是官方初步结果、单机调优、旧编译器/未随仓库发布 benchmark。**它证明了"端到端验证可行"和"性能可以接近手写 C"，但离"生产可用"还很远。**

**画面提示**：红黄绿灯表；"已验证/受信任/不保证"三栏图；AnTT 自述数字截图（标注来源 `antt/docs/overview.md`、截至 2026-12-16）；"立刻 OOM 满足任何契约"的小代码块。

---

### 14:40–16:30　结论：谁该关注，谁别碰

> 总结一下：Rattle 是什么？
>
> 它是 **Rust 的壳、契约的心、依赖类型证明助手的检查、程序逻辑的骨架、自验证后端到 x86/Linux 模型的最后一公里**。它把 60 年程序验证、20 年依赖类型、10 年 Rust/Iris 系逻辑、几年的可执行机器模型，和这一代 AI 证明代理，第一次完整地装进一个开源仓库。它最值得关注的不是"取代 Rust"，而是**它给出了一种 AI 时代软件质量的思路：人审规格、AI 补证明、内核做不可作弊的验收。**
>
> 但今天不要用它上生产：
> - **适合**：形式化方法/PL 研究者、想学端到端验证的工程师、高保障原型、AI 辅助证明研究者；
> - **不适合**：生产系统、多平台/大规模生态、需要长期维护/安全审计的项目。
>
> 如果你想自己试：官方需要 x86-64 Linux、32 GiB 内存、100 GB 盘，跑 `./bootstrap.sh` 4–6 小时，然后先跑 `echo hello | bazel run //tests/programs/cat` 和 `bazel test //tests/runner/stack:stack_test`。Windows 用户可以通过 Docker/WSL 2 绕行——但要注意关闭休眠、别用 Windows 目录 bind mount、内存和磁盘要留够。
>
> 我这台 Windows 主机上的 Docker 环境就是按这个搭的，并且已经完整跑通：官方自举 2026-12-22 00:44 成功（`EXIT 0`，Stage 4/5 逐字节一致，`build/rattle` 107 MB），冒烟 `cat`/`stack_test` 通过，`//compiler:proved //compiler:verdicts` 307 tests pass，`//...` 首轮 4091/4092 通过（唯一 `check_test` 并行超时后单独重跑 14.8s PASSED）。另外，我们也在一台 Apple Silicon Mac 上用社区移植版 `punnerud/rattle-macos` 真实跑通了 `--prove` 的通过/拒绝闭环：带 `requires { n < 42 } ensures { result ≤ 42 }` 的 `next` 被证明通过、运行退出 42；改成 `next(42)` 后证明被 `grind_qf` 拒绝、构建 exit 5、不生成可执行文件。记住它是社区移植、非官方，证明对象是 MIR，ARM64 后端/链接器/运行时仍是 trusted。
>
> 最后留三个值得继续观察的问题：
> 1. 前端什么时候能有形式语义，让"源码→MIR"也进入证明链？
> 2. AnTT 的内核/缓存要经过多少外部审计，才能让人放心把安全关键系统押上去？
> 3. 性能目标（10× debug、<100ms 增量、O3 对标 LLVM）什么时候能有独立复现的数据？
>
> 如果这期视频对你有帮助，欢迎三连；源码、报告和代码示例我会放在简介/评论区。我们下期见。

**画面提示**：三句话结论卡片；仓库 QR/链接；本机 Docker 终端真实状态（若此时已完成则展示 `bootstrap.exit=0`/`build/rattle`/测试结果；若未完成则展示真实的 Stage 1 日志）。**严禁使用伪造的"已完成"画面。**

---

## 三、代码演示清单与命令（按可用性排序）

> 详细说明见 `examples/README.md`。以下命令需在自举完成后的 `rattle-dev` 容器内、`/workspace/rattle/rattle` 目录执行。

### A0. 已实测可用的替代演示（Apple Silicon macOS 社区移植版，无需等待官方自举）

> 来源：社区移植 `punnerud/rattle-macos` release `rattle-native-aarch64-macos-2026-12-20`；实测环境 Apple M2 Pro / macOS 26.6.2 / 10 线程。**非官方、非 Anthropic 产物**；`--prove` 检查的是 MIR，ARM64 代码生成器/链接器/运行时仍是 trusted；不能当作官方 Linux 自举或官方测试结果。完整记录见主报告附录 B.5。

先设置环境（示例路径按实际放置位置替换）：

```sh
export PATH="$PWD/bin-shim:$PATH"   # 把 clang/cc 指向 /usr/bin，避免 Homebrew LLVM clang 找不到 dirent.h
export RATTLE_BIN="$PWD/prefix/bin/rattle"
export RATTLE_STORE="$PWD/store"
export RATTLE_PROVE_CACHE="$PWD/prove-cache"
```

> 本次实测机器的目录布局：`~/.orca/bots/rattle/rattle-work/` 下有 `prefix/`（编译器与库 bundle）、`src/`（`punnerud/rattle-macos` 源码，工具在 `src/rattle/tools/`）、`store/`、`prove-cache/`、`bin-shim/`、`demo/proved/`（`next(41)`）与 `demo/reject/`（`next(42)`）；把下面命令里的 `rattle/tools/...` 换成 `src/rattle/tools/...`、项目路径换成 `demo/proved/app.crates` 等即可原样运行。

示例项目（`src/` 来自仓库 `rattle/tools/arm64-port/M4.3/crates`）：

```rust
// mylib/src/lib.rt
#![total]
pub fn next(n: u8) -> u8 requires { n < 42 } ensures { result ≤ 42 } { n + 1 }
// app/src/main.rt
#![total]
fn main() -> u8 { mylib::next(41) }
```

```
mylib mylib/src/lib.rt std
app   app/src/main.rt std mylib
```

1. **验证器通过（核心演示）**
   ```sh
   bash rattle/tools/rattle-mac/build.sh app.crates --prove -o next
   ./next; echo "exit $?"     # 输出 exit 42
   ```
   实测输出要点：`rattle-mac: phase prove 27.4 s (... exit 0)`、`the verdict holds`、`built .../next in 28.1 s`（复跑：复用构建目录 `phase prove 27.4 s` / `built ... 28.1 s`；清空 `next.build` 重跑 `phase prove 46.0 s` / `built ... 46.7 s`）。首次 `--prove` 需先证明 logic + std：实测 927.4 秒（约 15.5 分钟，10 线程），缓存 6.7 GB；缓存后约 27–47 秒。verdict 旁生成 `next.mir`（检查过的 MIR）与 `objects.tsv`。

2. **验证器拒绝（最有冲击力）**
   把 `main.rt` 中的 `next(41)` 改成 `next(42)`（违反 `requires { n < 42 }`），在副本里重新构建：
   ```sh
   bash rattle/tools/rattle-mac/build.sh app.crates --prove -o next
   ```
   实测：`rattle-prove` 在 `app: theorem` 失败（清空构建目录后 `phase prove 34.0 s`、`build.sh` exit 5），报错
   ```
   error: change the statement, or bring in a hypothesis that rules out the values shown — `grind_qf`: the goal does not follow.
    --> .../app/proofs/Lib.antt:5:28
   5 | main-next-requires known = grind_qf
         ^^^^^^^^
   found 1 error
   rattle-prove: the theorem step of app failed (exit 1)
   ```
   `build.sh` 退出码 **5**，**不生成**可执行文件。构建后记得还原源码。

3. **proved hello + 系统调用 shim（可选，展示"proved std 的 write 走运行时 shim"）**
   ```sh
   bash rattle/tools/rattle-mac/build.sh rattle/tests/rattle-mac/prove-io.crates --prove -o hi
   RATTLE_SHIM_LOG=2 ./hi
   ```
   实测构建 30.0 s，输出 `Hello, world!`，随后打印
   `rattle-shim: write(0x1, 0x115c27e90, 0xe, 0x110728260, 0x1001, 0x1001) = 14`。
   口播点：proved 的 `std` 用 `--feature std/linux-calls`，系统调用经运行时 shim 转发；未 proved 的构建直接调 libSystem，`RATTLE_SHIM_LOG=2` 不会有这行。

4. **Hello world（unproved，备选）**
   ```sh
   bash rattle/tools/rattle-mac/build.sh hello.crates -o hello && ./hello   # Hello, world!
   ```
   约 2.3 秒；口播时强调这是 unproved 构建，没有 verdict。

> 限制：仅 arm64 macOS；proved 程序若调用 Rust/C 外部代码尚不能 `--prove`；proved `std` 用 `--feature std/linux-calls`，其系统调用由运行时 shim 转发。

5. **可玩小游戏彩蛋：Sokoban（可选，配套原创**普通 Rattle** 工程）**
   源码与完整说明见 [`examples/09_sokoban/README.md`](examples/09_sokoban/README.md)。在 `rattle-work/` 下：
   ```sh
   bash rattle/tools/rattle-mac/build.sh sokoban/sokoban.crates --prove -o sokoban/sokoban
   ./sokoban/sokoban          # w/a/s/d 或方向键移动，u 撤销，r 重开，n/p 切换关卡，q 退出
   printf 'w\nn\nawsddw\nn\nsaawsddddw\nn\ndwdwasasaw\nn\naawwssddddwwaaawwaasddaassdw\nn\nq\n' | ./sokoban/sokoban
   ```
   实测：`phase prove 26.5 s`、verdict 通过；脚本通关 5 关（1/6/10/10/28 步）。口播点：这是**普通 Rattle**，不是 Rust 方言：线性类型、无运行时检查的运算符、`specs/Lib.antt` 命名规范（`specs.Decrements n result`）、`dec` 的 `ensures { specs.Decrements n result }` 契约与 `proofs/Lib.antt` 手写 AnTT 证明（`grind_qf` 证明减法不下溢与返回契约）；把 `dec` 改成 `Some(n - 2)` 后 `grind_qf` 直接拒绝、`build.sh` exit 5 且不生成可执行文件。

### A. 若已有完成自举的编译器（推荐录制）

1. **Rust 方言 demo（开场/语法）**
   ```sh
   bazel run //tests/first_programs/fraction_arithmetic
   ```
   预期输出见 `examples/01_rust_dialect_fraction_arithmetic/expected.txt`。
   口播点：没有契约/proofs/，只加 `#![dialect(Rust)]`，得到"内存安全"判决；仍可能 panic/死循环/算错。

2. **契约/证明通过（核心演示）**
   ```sh
   bazel build //tests/programs/separate/a
   ```
   口播点：`max` 的 `ensures` + `specs/Lib.antt` + `proofs/Lib.antt`。构建通过通常无输出（除公理/提示），以退出码 0 为准。

3. **验证器拒绝（最有冲击力）**
   - 在临时副本/可还原状态下，把 `max` 的函数体 `if x < y { y } else { x }` 改成 `x`（或删除 `ensures`），重新 `bazel build //tests/programs/separate/a`。
   - 预期：构建失败并打印 open goal/反例（实际输出以终端为准，录屏保存）。
   - 还原后重新构建通过。
   - 口播点：契约不是注释，是构建必须满足的证明义务。

4. **`.dev` 增量 vs 完整构建（可选）**
   ```sh
   bazel run //tests/programs/separate/a.dev
   ```
   口播点：`.dev` 只重查变化、不产生最终 verdict；完整 `bazel build` 才是验证结论。

5. **exprc 顶层定理（大示例）**
   ```sh
   bazel build //examples/exprc/cli
   echo '1 2 add 7 mul neg' | bazel-bin/examples/exprc/cli/cli > program
   chmod +x program && ./program   # 预期打印 -21
   ```
   口播点：`compile` 的契约 `Prints result (twin.interpret expr)` 到 x86/Linux 模型；`#![total]` 终止/不 panic；CLI 驱动只有内存安全。

6. **zlib round-trip（可选）**
   ```sh
   bazel build //examples/zlib:programs --define=variant=faster
   echo hello | bazel-bin/examples/zlib/compress/compress | bazel-bin/examples/zlib/decompress/decompress
   ```
   口播点：三种实现同一规格；AVX-512 内联汇编也被证明；性能为官方 preliminary。

7. **unsafe 手写证明（可选，进阶）**
   ```sh
   bazel build //tests/programs/operations
   ```
   口播点：`BY_HAND.md`、分离逻辑、`impl Owns`/分配器票据；unsafe 不是跳过证明。

8. **AnTT 小例子（可选，需要 antt 独立项目）**
   - 使用 `examples/05_antt_bag/bag.antt`（需放入带 `antt-project.json`/mounts 的 AnTT 项目；简单起见可只展示源码）。
   - 口播点：HIT 路径构造子、`unfolding sum`、`refl`。

### B. 若录制时自举未完成

- **方案 1**：先录"概念+源码+架构图+仓库官方结果（标注来源）"版本，旁白明确"本机正在编译 Stage 1，完整实测会在后续视频/更新中补上"；不要用 `--unproved` 冒充验证。
- **方案 2**：在云 Linux 主机/已完成构建的机器上录制上述命令，真实输出替换 `[待实测]`。
- **方案 3**：只读演示仓库文件（`GUIDE.md`、`THREAT_MODEL.md`、`exprc/README.md`、`zlib/README.md`、`ray_tracer/README.md`）与 `examples/` 代码，把"拒绝演示"留到附录/下期。

---

## 四、常见口误/风险检查表（录前过一遍）

- [ ] 不说"Rattle 是 Rust 的分支/替代品/超集"——它是新语言，有 Rust 方言。
- [ ] 不说"已经比 Rust 快 10 倍 / 增量 100ms 已实现 / 已超越 LLVM O3"——是目标，且无公开实测表。
- [ ] 不把 zlib 1.5× / ray tracer 0.9× 说成独立评测——官方 preliminary、硬件/版本受限、benchmark 未入库。
- [ ] 不说"整个编译器/整个二进制已被验证"——只有 MIR→可执行文件有证明；前端、`rattle` 二进制、模型匹配是 trusted/测试。
- [ ] 不说"证明通过就没有 bug/绝对安全"——规格可能错/弱、可信基有新漏洞、资源/时序/侧信道/FFI 不在保证内。
- [ ] 不说"GRH 证明已通过同行评审"——未同行评审。
- [ ] 不说"Mathlib 原样直接用"——是翻译成 AnTT；检查耗时是 preliminary。
- [ ] 提到 AnTT 591 wrong yes 等数字时注明来源（`antt/docs/overview.md`，截至 2026-12-16 自述，包含攻击/历史版本，不等于日常源码每天被骗过）。
- [ ] 提到本机环境时：明确 Windows Docker 自举"进行中/未完成"（不展示伪造日志）；提到 macOS 实测时明确说是社区移植版、非官方、proof 检查 MIR、后端 trusted，不渲染成"官方完整验证已通过"；若视频发布时官方自举已完成，再更新为真实结果。
- [ ] 讲历史时：说"先驱很多、完整组合新"，不说"人类第一门可验证语言"。
- [ ] 讲"准确性"时：务必讲清"规格审查"和"验证器只能保证代码满足规格"，这恰是视频的深度所在。
- [ ] 结尾提醒：research preview、不维护、不接受贡献、未安全审计、不得用于生产或验证不可信/恶意代码。

---

## 五、可选补充素材（若视频想做系列/Q&A）

1. **5 分钟短版**：只讲"Rust 的壳 + 运算符证明义务 + max/Vec::at + 验证器拒绝 + AnTT/后端/可信基图 + 3 条局限"。
2. **技术深潜版**：AnTT 的 cubical/HIT/opaque/并行缓存/两套内核；RustBelt 系程序逻辑；MIR 语义与 x86-TSO 后端；Leveled Mutex/终止/弱内存；exact `exprc` 证明结构。
3. **对照版**：Rattle vs Rust vs Verus vs F*/Low* vs Dafny/SPARK vs Lean/Coq vs CompCert/CakeML——用报告 §4.5 大表。
4. **实测版（自举完成后）**：记录 `bootstrap.exit`、`build/rattle`、`cat`、`stack_test`、完整测试耗时/失败点、exprc/zlib 运行；把真实输出替换本稿中的占位。
5. **macOS 社区移植版实拍（已可用）**：按第三节 A0 录制 proved 通过/拒绝演示（`next(41)` 退出 42；`next(42)` 被拒、exit 5），并在画面角标注明"社区移植版（非官方）· proof 检查 MIR · 后端 trusted"。

---

## 六、资料与事实核查入口

- 主报告：[`rattle-report-zh.md`](rattle-report-zh.md)（含每节证据路径）
- 示例说明：[`examples/README.md`](examples/README.md)
- 仓库文档（本地副本 `research/`）：`README.md`、`rattle/docs/GUIDE.md`、`rattle/docs/REFERENCE.md`、`rattle/docs/THREAT_MODEL.md`、`rattle/docs/THREAT_MODEL_DETAILS.md`、`antt/README.md`、`antt/docs/overview.md`、`RELATED_WORK.md`、`bootstrap/README.md`、`skills/rattle/SKILL.md`、`skills/antt/SKILL.md`
- 官方仓库：<https://github.com/anthropics/rattle>
- 公开报道与外部评论（非技术权威）：见主报告附录 A.2

> **发布前最后一步**：如果自举已完成或有任何新进展，先更新本稿与主报告附录 B 的真实状态/真实输出，再发布视频。
