# Sokoban in Rattle（推箱子 · 普通 Rattle）

用**普通 Rattle**（非 Rust 方言，无 `#![dialect(Rust)]`）写的终端推箱子小游戏：5 个内置关卡、撤销/重开、上下关切换、彩色终端画面；带 `requires`/`ensures` 契约与手写 AnTT 证明，用 Rattle 的 `--prove` 工具链得到 verdict 并原生运行在 Apple Silicon macOS 上。

- 语言/编译器：社区移植版 Rattle `punnerud/rattle-macos`（release `rattle-native-aarch64-macos-2026-12-20`，**非 Anthropic 官方产物**）
- 证明范围：`--prove` 检查程序 MIR，verdict holds；ARM64 代码生成器/链接器/运行时仍为 trusted
- 本工程：`src/main.rt` 源码 + `specs/Lib.antt` 命名规范 + `proofs/Lib.antt` 手写证明 + `sokoban.crates` 清单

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

本机实测：`phase prove 26.3 s`（`rattle-prove exit 0`），`built .../sokoban/sokoban in 26.9 s`；verdict 旁生成 `sokoban/sokoban.build/prove/sokoban.mir` 与 `objects.tsv`。

## 普通 Rattle 的写法与证明

- **线性类型**：自定义类型按 Rattle 规则标注 `#[derive(Clone, Copy)]`（`Tile`/`Dir`）或 `#[derive(Clone, Drop)]`（`State`）/`#[derive(Drop)]`（`Game`）；`Vec`/`String` 等库类型正常析构。
- **运算符无运行时检查**：下标与整数运算在普通 Rattle 里都会产生证明义务。为把证明负担压到最小，代码大部分用 `.get()`/`.get_mut()` 取 `Option`、用 `wrapping_add`/`wrapping_sub`/`wrapping_mul` 做坐标与计数增量（不需要证明不溢出）；这样安全 verdict 由编译器生成的证明义务自动通过。
- **契约 + `specs/` 命名规范 + 手写 AnTT 证明**：真正用普通运算符的辅助函数带契约；契约引用的谓词放在 `specs/Lib.antt`（AnTT 定义），证明放在 `proofs/Lib.antt`：

```rust
/// One less, unless the coordinate is already zero.
fn dec(n: usize) -> Option<usize>
    ensures { specs.Decrements n result }
{
    if n == 0 {
        None
    } else {
        Some(n - 1)
    }
}
```

`specs/Lib.antt`（契约用的命名谓词）：

```antt
-- Named specifications used by the Sokoban game's contracts.

from Prim.Native.Nat use ℕ, ◌<◌, ◌-◌
from std.Option use Option, none, some
from std.Path use ◌≡◌

-- `dec n` is `none` at zero, and `some (n - 1)` above zero.
abbrev pub Decrements : (n : ℕ) → Option ℕ → Type 0
Decrements n result = (n ≡ 0 → result ≡ none) × (0 < n → result ≡ some (n - 1))
```

`proofs/Lib.antt` 用 `grind_qf` 证明两个目标：减法不下溢（`dec-overflow_sub-result`，即 `1 ≤ n`）与返回契约 `dec-returns`（`n ≡ 0 → result ≡ none` 且 `0 < n → result ≡ some (n - 1)`）。`step` 的向上/向左移动直接调用 `dec`。

### 证明拒绝演示（改错 → 构建失败）

把 `dec` 的返回改成 `Some(n - 2)`（契约不变），重新 `--prove`：

```
phase prove 16.3 s (rattle-prove exit 1)
dec-overflow_sub-result known = grind_qf
  ... the goal fails, where it asks for `2 ≤ known.args.n`, at `known.args.n` = `1`
dec-returns known = grind_qf
  ... it asks for `Path ℕ (known.args.n - 2) (known.args.n - 1)`
found 2 errors
```

`build.sh` 退出码 **5**，**不生成**可执行文件（日志保存在 `reject-demo.log`）。这证明：契约不是注释，`grind_qf` 真的会因为实现与契约不符而拒绝。

## 验证结果

- 5 个关卡均用 BFS 求解器（`../tools/sokoban_solve.py`）确认可解；
- 用脚本把 5 关的解通过 stdin 喂给程序，实测全部通关（日志：`playthrough.log`）：
  - 第 1 关 `w`（1 步）
  - 第 2 关 `awsddw`（6 步）
  - 第 3 关 `saawsddddw`（10 步）
  - 第 4 关 `dwdwasasaw`（10 步）
  - 第 5 关 `aawwssddddwwaaawwaasddaassdw`（28 步）
- 额外验证了方向键转义序列（`\x1b[A/B/C/D`）、阻挡提示 `(blocked)`、撤销 `u`、重开 `r`、上下关 `p/n`、未知按键提示（日志：`interaction.log`）。

一次脚本通关可这样复现：

```sh
printf 'w\nn\nawsddw\nn\nsaawsddddw\nn\ndwdwasasaw\nn\naawwssddddwwaaawwaasddaassdw\nn\nq\n' | ./sokoban/sokoban
```

## 代码结构（`src/main.rt`，约 544 行）

- `level_text()` / `level_count()`：5 个关卡文本（`#` 墙、`.` 目标、`$` 箱、`*` 箱在目标、`@` 玩家、`+` 玩家在目标）
- `dec()`：带 `specs.Decrements` 契约的辅助函数；`specs/Lib.antt` 定义规范，`proofs/Lib.antt` 给出两份证明
- `Tile` / `Dir`：`#[derive(Clone, Copy)]` 枚举
- `State`：`#[derive(Clone, Drop)]`，平铺 `Vec<Tile>` + `Vec<bool>`、玩家行列、步数/推动数；`parse()`、`index()`、`step()`、`is_wall()`、`has_box()`、`set_box()`、`try_move()`、`is_won()`、`render()`
- `Game`：`#[derive(Drop)]`，关卡索引 + 当前 `State` + `Vec<State>` 撤销历史；`new()`/`reset()`/`load()`/`attempt()`/`undo()`
- `run()`：`#[unconfined]`，`io::stdin().read_line` 逐行读入，解析 `w/a/s/d`、方向键 ESC 序列及控制键；`main()` 调用 `run()` 返回退出码 0
- `print_banner()`/`print_help()`/`show()`/`do_move()`：`#[unconfined]` 输出函数，ANSI 颜色由 `render()` 生成

## 已知限制

- 终端是行模式（canonical mode）：每次移动需要回车，不是逐键无回显（Rattle 标准库目前没有 termios/raw-mode 封装）。
- 仅支持 ASCII 关卡；没有关卡编辑器/存档/自动求解提示。
- 仅 arm64 macOS（社区移植）；官方 Rattle 仍只支持 x86-64 Linux。
- 为减少证明负担，大部分坐标/计数运算用 wrapping 操作；`dec` 演示了真正带契约与手写证明的函数。完整功能正确性（如箱数守恒）没有形式化，verdict 保证的是安全性与已写契约。
- 这是演示项目，非生产代码；社区移植版非 Anthropic 官方产物。
