# 视频与报告配套示例

本目录收集报告第 2、4 章引用和视频可用的真实代码。`01`–`07` 来自 `anthropics/rattle` 仓库快照（2026-12-17 下载）或仓库文档中的示例；`09_sokoban/` 是本报告配套原创的 Rattle 小游戏；**没有凭空改写后声称已验证**。本机 Windows Docker 官方自举已成功（见报告附录 B）；另：报告附录 B.5 记录了一组在 Apple Silicon Mac 上用社区移植版（`punnerud/rattle-macos`）实测跑通的 proved 通过/拒绝演示（缓存后约 27–47 s），可作为视频替代画面，但须注明非官方、proof 检查 MIR、ARM64 后端 trusted。

| 目录/文件 | 来源 | 性质 | 视频用途 | 验证状态 |
|---|---|---|---|---|
| `01_rust_dialect_fraction_arithmetic/` | `rattle/tests/first_programs/fraction_arithmetic/` | 完整可运行小程序，`#![dialect(Rust)]` | 开场：普通 Rust 风格代码不写契约也能获得内存安全 verdict | 仓库测试（`expected.txt` 可对比输出）；本机未跑 |
| `02_max_contract/crate_a/` | `rattle/tests/programs/separate/a/` | 完整测试 crate：`max` + `best` + `Tally` + `async` + `specs/` + `proofs/` | 最小契约/证明闭环：`max` 的 `ensures` + `specs.Lib.antt` + `proofs/Lib.antt` | 仓库测试 crate；本机未跑 |
| `03_even_contract/even.rt` | `rattle/docs/GUIDE.md` §Invariants and models | 文档示例片段 | 讲解 ghost 字段（类型不变量）与 `Model`（数学抽象） | 文档示例，未作为独立 crate 编译 |
| `04_exprc_reference/` | `rattle/examples/exprc/` 的 `src/assembler.rt`、`proofs/Compile.antt`、`proofs/Invariants.antt` | 大示例中的片段 | 讲解运算符证明义务（`mod_rm`/`number`）、循环不变量与度量（`little_endian`）、真实 AnTT 证明文件 | 仓库示例的一部分；整体需按 README 构建，本机未跑 |
| `05_antt_bag/bag.antt` | `antt/README.md` Example | AnTT 文档示例 | 展示 an TT 的 HIT（高阶归纳类型）：无序 `Bag` 与 `sum` 的路径构造 | 文档示例，未单独 `antt check` |
| `06_unsafe_operations/` | `rattle/tests/programs/operations/` 的 `src/main.rt`、`proofs/Lib.antt` | 验证 unsafe 的完整测试程序 | 展示 `unsafe` 不是关闭验证，而是交给分离逻辑手写证明 | 仓库测试（BY_HAND 引用）；本机未跑 |
| `07_vec_at/vec_at.rt` | 根 `README.md` 与 `tests/programs/vec/vec/src/lib.rt` 片段 | 片段 | 展示 `requires` 证明下标在界内、运行时无边界检查 | 仓库 README 引用；本机未跑 |
| `09_sokoban/` | 本报告配套原创（**普通 Rattle**，非 Rust 方言；`src/main.rt` + `specs/Lib.antt` + `proofs/Lib.antt` + `BUILD.bazel`） | 完整可构建/可玩的终端推箱子：5 关、撤销/重开、上下关、方向键、彩色终端画面；`State`/`Game` 的 `Model`、契约（`dec`、`parse`、`try_move`、`Game::*`）、`#[total]`/`#[never_panics]`、受检算术（无 `wrapping_*`）、默认 tactic + `dec` 手写 AnTT 证明 | 视频可选彩蛋：用普通 Rattle 写一个可玩游戏，展示 `specs/` + 契约 + Model、验证器通过/改错拒绝、五关通关 | 官方 Linux Rattle `bazel build` 含 theorem/verdict 通过；`reject-demo.log`、`playthrough.log`、`interaction.log` 已随目录提供；macOS 社区版 `--prove` 也可运行 |

## 真实验证时怎么放进仓库

本目录不能直接对 `examples` 运行 `bazel`；它们应放回 Rattle 仓库对应路径（或复制到自己的 Bazel module 中）：

- 方式 A（最省事）：从 `examples/01_.../` 复制到容器 `/workspace/rattle/rattle/tests/first_programs/fraction_arithmetic/`（若已存在则本来就相等），然后：
  ```sh
  docker exec rattle-dev bash -lc 'cd /workspace/rattle/rattle && bazel run //tests/first_programs/fraction_arithmetic'
  ```
  预期输出见 `expected.txt`（需先完成自举；首次会检查逻辑与标准库，约 5 分钟）。
- 方式 B（契约/证明闭环）：直接运行仓库已有测试：
  ```sh
  docker exec rattle-dev bash -lc 'cd /workspace/rattle/rattle && bazel build //tests/programs/separate/a'
  ```
  去掉 `max` 的 `ensures` 或在函数体里返回 `x`，构建会打印未闭合目标并失败——这是视频里最有说服力的一幕。改完记得还原。
- 方式 C（大示例）：`bazel build //examples/exprc/cli`，然后按 `exprc/README.md` 运行：
  ```sh
  echo '1 2 add 7 mul neg' | bazel-bin/examples/exprc/cli/cli > program && chmod +x program && ./program   # 打印 -21
  ```
- 方式 D（无证明快速体验，**无任何保证**，仅用于隔离环境演示）：
  ```sh
  rattle build --unproved --crate-name ... ...
  ```
  不建议把它当作"已验证"演示；完整说明见 `rattle/README.md` "Building without proofs"。
- 方式 E（配套小游戏 `09_sokoban/`）：官方 Linux Rattle 下把目录复制进 Rattle 仓库的 Bazel 包后构建（见该目录 `README.md`）：
  ```sh
  cp -r 09_sokoban /path/to/rattle/rattle/tests/sokoban_demo
  cd /path/to/rattle/rattle && bazel build //tests/sokoban_demo:sokoban
  ```
  或用本报告的 macOS 社区移植版工具链构建（主报告附录 B.5）：
  ```sh
  bash rattle/tools/rattle-mac/build.sh sokoban.crates --prove -o sokoban
  ./sokoban
  ```
  拒绝演示：把 `dec` 的 `Some(n - 1)` 改成 `Some(n - 2)` 再 `--prove`，`grind_qf` 报错、`build.sh` exit 5、不生成可执行文件。

## 已知限制

- 官方自举已完成（附录 B），方式 A–E 可在官方容器内按实际日志/退出码运行。
- `04_exprc_reference/assembler.rt` 依赖 `exprc` crate 的其他模块和 `specs/`；只贴片段用于讲解，不能单独编译。
- `03_even_contract/even.rt`、`05_antt_bag/bag.antt`、`07_vec_at/vec_at.rt` 是文档片段，不是独立可构建 crate。
- 本仓库是 research preview，不维护、不接受贡献、未做安全审计；不要用 `--unproved` 的结果作安全结论。
