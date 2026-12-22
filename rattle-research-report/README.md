# Rattle 调研报告

Anthropic 开源语言 **Rattle**（`anthropics/rattle`）的中文调研报告、视频讲稿与配套代码示例。

> 基于仓库 `main` 分支快照（2026-12-17）及仓库文档整理；报告日期 2026-12-21。
> Rattle/AnTT 均为 **Research preview**：不维护、不接受贡献、未安全审计、不得用于生产。本报告不是 Anthropic 官方文档，性能/规模数字多为仓库作者自述或 preliminary，未独立复现。

## 文件

- [`rattle-report-zh.md`](./rattle-report-zh.md)：完整调研报告（约 1470 行）
  - 基本语法（Rust 方言、线性类型、契约、AnTT、证明、示例）
  - 核心设计关键点（MIR 语义、AnTT 小内核、验证后端、自举、并发/异步、信任边界）
  - 与传统语言的区别：为什么能提高代码准确性（分层表、对比大表、边界与风险）
  - 设计灵感与历史谱系："以前有没有"、"为什么以前没有/为什么现在"
  - 补充章节（生态、局限、FAQ、开放问题、术语表）、结论与参考资料
- [`video-script-zh.md`](./video-script-zh.md)：15–18 分钟视频分镜、逐段口播稿、演示命令与"事实核查红绿灯"
- [`summary.html`](./summary.html)：一页速览（浏览器直接打开）
- [`examples/`](./examples/)：9 组真实代码示例（Rust 方言分数程序、`max` 契约与证明、`Even` 不变量、`Vec::at`、exprc 溢出/循环证明、AnTT `Bag`、unsafe 分离逻辑证明等）；来源与验证状态见 [`examples/README.md`](./examples/README.md)。其中 [`09_sokoban/`](./examples/09_sokoban/) 是本报告配套原创的**普通 Rattle** 推箱子小游戏（带 `specs/Lib.antt` 命名规范、契约与手写 AnTT 证明），已在 macOS 社区移植版实测 `--prove` 通过、改错被拒并脚本通关

## 证据与状态说明

- 报告中的〔仓库〕事实来自 `anthropics/rattle` 源码与文档；〔公开〕仅用于发布/媒体信息；〔分析〕为本报告判断。
- 本机 Docker 实测记录见报告附录 B；截至本报告整理时官方源码自举仍在 Stage 1（未完成），本机尚未运行官方 `build/rattle` 的 proof/verdict 测试。
- Apple Silicon macOS 社区移植版（`punnerud/rattle-macos`）的 proved 构建与拒绝演示已在另一台 Mac 上实测跑通（首次证明 927.4 s / 缓存后约 27–47 s，`next(41)` 退出 42；`next(42)` 被拒绝、`build.sh` exit 5、不生成可执行文件），见报告附录 B.5；它是非官方移植，证明检查 MIR，ARM64 后端/链接器/运行时尚为 trusted，不能当作官方验证结果。
- 所有示例均标注来源与"是否已验证"；请勿把 unproved 编译运行或社区预编译版当作官方验证结果。
