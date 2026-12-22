# Sokoban in Rattle（推箱子）

用 Rattle 的 **Rust 方言**（`#![dialect(Rust)]`）写的终端推箱子小游戏：5 个内置关卡、撤销/重开、上下关切换、彩色终端画面，可用 Rattle 的 `--prove` 工具链得到 verdict 并原生运行在 Apple Silicon macOS 上。

- 语言/编译器：社区移植版 Rattle `punnerud/rattle-macos`（release `rattle-native-aarch64-macos-2026-12-20`，**非 Anthropic 官方产物**）
- 证明范围：`--prove` 检查程序 MIR，Rust 方言获得"内存安全"verdict；ARM64 代码生成器/链接器/运行时仍为 trusted；方言 desugaring 由测试而非证明保证
- 本工程：`src/main.rt` 单文件源码 + `sokoban.crates` 清单

## 玩法

- 目标：把所有箱子 `$` 推到目标点 `.` 上；箱子在目标点上显示为绿色 `*`，玩家在目标点上显示为 `+`。
- 只能推、不能拉；一次只能推一个箱子；不能穿墙或穿箱。
- 控制器：
  - `w` `a` `s` `d` 或方向键：移动/推箱子（终端按行输入，按完回车生效）
  - `u`：撤销上一步（包括移动计数）
  - `r`：重开当前关
  - `n` / `p`：下一关 / 上一关
  - `h` 或 `?`：帮助
  - `q`：退出（EOF 也会正常退出）

## 构建与运行

在 `rattle-work/` 下：

```sh
export PATH="$PWD/bin-shim:$PATH"
export RATTLE_BIN="$PWD/prefix/bin/rattle"
export RATTLE_STORE="$PWD/store"
export RATTLE_PROVE_CACHE="$PWD/prove-cache"

# 证明并构建（verdict）
bash src/rattle/tools/rattle-mac/build.sh sokoban/sokoban.crates --prove -o sokoban/sokoban

# 交互游玩
./sokoban/sokoban
```

本机实测：`phase prove 27.0 s`（`rattle-prove exit 0`），`built .../sokoban/sokoban in 27.6 s`；verdict 旁生成 `sokoban/sokoban.build/prove/sokoban.mir` 与 `objects.tsv`。

> 说明：Rust 方言里整数溢出、除零、越界索引会 panic（运行时检查），所以本游戏不需要像普通 Rattle 那样为每个 `+`/索引写 AnTT 证明；它仍然经过同一套 `--prove` 流程并获得安全 verdict。这是 Rattle 官方为"现有 Rust 风格代码渐进入口"设计的模式。

## 验证结果

- 5 个关卡均用 BFS 求解器（`../tools/sokoban_solve.py`）确认可解；
- 用脚本把 5 关的最优/可行解通过 stdin 喂给程序，实测全部通关（日志：`playthrough.log`）：
  - 第 1 关 `w`（1 步）
  - 第 2 关 `awsddw`（6 步）
  - 第 3 关 `saawsddddw`（10 步）
  - 第 4 关 `dwdwasasaw`（10 步）
  - 第 5 关 `aawwssddddwwaaawwaasddaassdw`（28 步）
- 额外验证了方向键转义序列（`\x1b[A/B/C/D`）、阻挡提示 `(blocked)`、撤销 `u`、重开 `r`、上下关 `p/n`、未知按键提示（日志：`interaction.log`）。

一次脚本通关可这样复现：

```sh
printf 'w\nn\nawsddw\nn\nsaawsddddw\nn\ndwdwasasaw\nn\naawwssddddwwaaawwaasddaassdw\nn\nq\n' | ./sokoban
```

## 代码结构（`src/main.rt`）

- `Tile`：`Wall / Floor / Goal`；`Dir`：四方向
- `State`：静态地形 + 箱子网格 + 玩家位置 + 步数/推动次数；`parse()` 解析关卡文本；`try_move()` 处理前进/推箱/阻挡；`is_won()` 判断通关；`render()` 生成带 ANSI 颜色的棋盘
- `Game`：关卡索引 + 当前 `State` + `Vec<State>` 撤销历史；`attempt()`/`undo()`/`reset()`/`load()`
- `run()`：读取 stdin 原始字节、解析 `w/a/s/d`、方向键 ESC 序列及控制键，驱动游戏循环；`main()` 调用 `run()` 返回退出码 0

## 已知限制

- 终端是行模式（canonical mode）：每次移动需要回车，不是逐键无回显；这是因为 Rattle 标准库目前没有 termios/raw-mode 封装。
- 仅支持 ASCII 关卡；没有关卡编辑器/存档；没有解谜提示/自动求解器。
- 仅 arm64 macOS（社区移植）；官方 Rattle 仍只支持 x86-64 Linux。
- 这是演示项目，非生产代码；社区移植版非 Anthropic 官方产物。
