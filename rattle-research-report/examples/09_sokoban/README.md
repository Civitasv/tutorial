# Sokoban in Rattle（推箱子 · 普通 Rattle）

用**普通 Rattle**（非 Rust 方言，无 `#![dialect(Rust)]`）写的终端推箱子小游戏：5 个内置关卡、撤销/重开、上下关切换、彩色终端画面；带 `requires`/`ensures` 契约、`Model` 抽象、手写 AnTT 证明与 `#[total]`/`#[never_panics]` 属性。

- 官方 Linux 构建：`BUILD.bazel` + 官方自举产出的 `build/rattle` 与 Bazel；本目录已实测 `bazel build`（含 `theorem`/`verdict` 证明检查）通过。
- macOS 社区移植版：`punnerud/rattle-macos`（release `rattle-native-aarch64-macos-2026-12-20`）的 `--prove` 也可构建；这是**非 Anthropic 官方产物**，`--prove` 检查 MIR，ARM64 代码生成器/链接器/运行时仍为 trusted。
- 本工程：`src/main.rt` + `specs/Lib.antt` + `proofs/Lib.antt` + `BUILD.bazel` + `sokoban.crates` + 日志（`playthrough.log`、`interaction.log`、`reject-demo.log`）。

## 玩法

- 目标：把所有箱子 `$` 推到目标点 `.` 上；箱子在目标点上显示为绿色 `*`，玩家在目标点上显示为 `+`。
- 只能推、不能拉；一次只能推一个箱子；不能穿墙或穿箱。
- 控制器（字母大小写均可）：
  - `w` `a` `s` `d` 或方向键：移动/推箱子（终端按行输入，按完回车生效）
  - `u`：撤销上一步（包括移动计数）
  - `r`：重开当前关
  - `n` / `p`：下一关 / 上一关
  - `h` 或 `?`：帮助
  - `q`：退出（EOF 也会正常退出）

## 构建与运行

### 官方 Linux（x86-64 Linux + 已自举的 `build/rattle` + Bazel）

把本目录复制到 Rattle 仓库的某个 Bazel 包（例如 `tests/sokoban_demo/`）：

```sh
cp -r 09_sokoban /path/to/rattle/rattle/tests/sokoban_demo
cd /path/to/rattle/rattle
# 注意：从 Windows 复制时文件可能是 CRLF，AnTT 要求 LF；先转换：
#   find tests/sokoban_demo -type f -exec sed -i 's/\r$//' {} +
bazel build //tests/sokoban_demo:sokoban
./bazel-bin/tests/sokoban_demo/sokoban
```

本目录在官方 Linux `build/rattle` 上实测：`bazel build` 通过（含 `state`/`game` 的 theorem 与 verdict 证明），五关通关与交互脚本见下文日志。

### macOS 社区移植版（Apple Silicon）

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

## 普通 Rattle 的写法与证明

### 契约、Model 与属性

- **线性类型**：自定义类型按 Rattle 规则标注 `#[derive(Clone, Copy)]`（`Tile`/`Dir`）或 `#[derive(Clone, Drop)]`（`State`）/`#[derive(Drop)]`（`Game`）；`Vec`/`String` 等库类型正常析构。
- **`Model` 抽象**：`specs/Lib.antt` 定义 `StateView`（玩家行列、棋盘尺寸、moves/pushes）和 `GameView`（`level` + `StateView`）；`impl Model for State/Game` 让契约可以只谈这些数学字段，而不暴露内部 `Vec` 细节。
- **契约**：
  - `dec(n)`：`ensures { specs.Decrements n result }`（`n=0` 返回 `None`；`0<n` 返回 `Some(n-1)`），`#[total]`；
  - `State::parse`：`#[never_panics]`，`ensures { result.moves ≡ 0 × result.pushes ≡ 0 }`；
  - `State::try_move`：`#[total]`，`ensures blocked { result ≡ false → self.new ≡ self.old }`（走不通时状态完全不变）；
  - `Game::new`：`#[never_panics]`，初始 `moves/pushes = 0`；
  - `Game::reset` / `Game::load`：`#[never_panics]`，重置后 `moves/pushes = 0`；
  - `Game::attempt` / `Game::undo`：`#[never_panics]`，失败时 `self.new ≡ self.old`。
- **属性**：`dec`、`level_text`、`level_count`、`State::index`、`State::step`、`State::is_wall`、`State::has_box`、`State::set_box`、`State::try_move` 标 `#[total]`；`State::parse`、`State::is_won`、`State::render` 与 `Game` 的 `new/reset/load/attempt/undo` 标 `#[never_panics]`。
- **`specs/Lib.antt`（命名谓词与视图）**：

```antt
-- `dec n` is `none` at zero, and `some (n - 1)` above zero.
abbrev pub Decrements : (n : ℕ) → Option ℕ → Type 0
Decrements n result = (n ≡ 0 → result ≡ none) × (0 < n → result ≡ some (n - 1))

pub record StateView : Type 0 where
  pub row : ℕ
  pub col : ℕ
  pub rows : ℕ
  pub cols : ℕ
  pub moves : ℕ
  pub pushes : ℕ
```

- **`proofs/Lib.antt`**：用 `pub from Rattle.core.specs.Lemmas.Auto use auto as default_tactic` 让默认 tactic 关闭自动义务；`dec` 的两个目标（`dec-overflow_sub-result` 证明减法不下溢、`dec-returns` 证明返回契约）用 `grind_qf` 手写。

### 运算符：尽量用受检算术，而不是 wrapping

- **完全不再使用 `wrapping_*`**。
- 受检算术（由证明义务保证）：
  - `State::index`：`r.checked_mul(self.cols)?.checked_add(c)`，并由边界检查保证 `r < rows && c < cols`；
  - `State::step`：上/左使用有契约的 `dec`；下/右使用 `checked_add(1)` 后再比较边界；
  - `State::parse` / `State::render` / `State::is_won` 中的循环索引 `i += 1`、`c += 1`，以及向最后一行补齐的 `while c < cols { c += 1 }`，都由默认 tactic 自动证明不溢出；
  - `run` 的 `i += 1`、`game.level > 0` 后的 `game.level - 1` 为受检运算；下一关用 `checked_add(1)` + 边界判断。
- 有意使用 `saturating_add`（不证明上界、但不回绕）的地方：`parse` 的行/列/字符计数、`moves/pushes` 统计、`show` 的关卡号显示、方向键 ESC 序列的前瞻与偏移。这些位置溢出只可能出现在极端输入，语义是饱和而不是回绕，并有注释/README 说明。
- 注意：`State::parse` 是 `#[never_panics]`，但 `parse` 的若干 `saturating_add` 与 `while` 循环不含终止度量（不是 `#[total]`）；`run`/`show` 等 IO 函数保持 `#[unconfined]`，没有 `always io`/`ensures io` 契约。

### 证明拒绝演示（改错 → 构建失败）

把 `dec` 的返回改成 `Some(n - 2)`（契约不变），重新构建：

```
error: list a hypothesis at its arguments, write the step by hand, or call `grind` — `grind_qf` finds no proof, but the goal may hold
  --> tests/sokoban_demo/proofs/Lib.antt:10:33
   |
10 | dec-overflow_sub-result known = grind_qf
   |                                 ^^^^^^^^
      ... the goal fails, where it asks for `2 ≤ known.args.n`, at `known.args.n` = `1`
...
error: ... `dec-returns` ...
      ... it asks for `Path ℕ (known.args.n - 2) (known.args.n - 1)`
found 2 errors
```

构建以退出码 1 失败、**不生成**可执行文件。完整日志见 `reject-demo.log`（Linux 官方 Rattle 实测；macOS 社区版同样拒绝）。说明契约不是注释，`grind_qf` 会因实现与契约不符而拒绝。

## 验证结果

- 5 个关卡均确认可解；解法通过 stdin 喂给程序，实测全部通关（日志：`playthrough.log`）：
  - 第 1 关 `w`（1 步）
  - 第 2 关 `awsddw`（6 步）
  - 第 3 关 `saawsddddw`（10 步）
  - 第 4 关 `dwdwasasaw`（10 步）
  - 第 5 关 `aawwssddddwwaaawwaasddaassdw`（28 步）
- 交互测试（日志：`interaction.log`）：帮助 `h`、阻挡 `(blocked)`、撤销 `u`、重开 `r`、下一关/上一关 `n`/`p`、未知按键提示、退出 `q` 均符合预期；方向键转义序列与 EOF 退出也已验证（本机官方 Linux 构建）。
- 一次脚本通关可这样复现（在容器内用官方 Bazel 构建后）：

```sh
printf 'w\nn\nawsddw\nn\nsaawsddddw\nn\ndwdwasasaw\nn\naawwssddddwwaaawwaasddaassdw\nn\nq\n' \
  | ./bazel-bin/tests/sokoban_demo/sokoban
```

## 代码结构（`src/main.rt`）

- `level_text()` / `level_count()`：5 个关卡文本（`#` 墙、`.` 目标、`$` 箱、`*` 箱在目标、`@` 玩家、`+` 玩家在目标）；`#[total]`
- `dec()`：带 `specs.Decrements` 契约的辅助函数；`specs/Lib.antt` 定义规范，`proofs/Lib.antt` 给出两份证明；`#[total]`
- `Tile` / `Dir`：`#[derive(Clone, Copy)]` 枚举
- `State`：`#[derive(Clone, Drop)]`，平铺 `Vec<Tile>` + `Vec<bool>`、玩家行列、步数/推动数；`impl Model for State` 映射到 `specs.StateView`；`parse()`（`#[never_panics]`，末尾补齐最后一行）、`index()`（`checked_mul`/`checked_add`）、`step()`（`dec`/`checked_add`）、`is_wall()`、`has_box()`、`set_box()`、`try_move()`（`#[total]`，失败不变契约）、`is_won()`（`#[never_panics]`，要求至少有一个箱子）、`render()`
- `Game`：`#[derive(Drop)]`，关卡索引 + 当前 `State` + `Vec<State>` 撤销历史；`impl Model for Game` 映射到 `specs.GameView`；`new()`/`reset()`/`load()`/`attempt()`/`undo()` 带契约
- `run()`：`#[unconfined]`，`io::stdin().read_line` 逐行读入，解析 `w/a/s/d`（大小写）、方向键 ESC 序列及控制键；`main()` 调用 `run()` 返回退出码 0
- `print_banner()`/`print_help()`/`show()`/`do_move()`：`#[unconfined]` 输出函数，ANSI 颜色由 `render()` 生成

## 已知限制

- 终端是行模式（canonical mode）：每次移动需要回车，不是逐键无回显（Rattle 标准库目前没有 termios/raw-mode 封装）。
- 仅支持 ASCII 关卡；没有关卡编辑器/存档/自动求解提示；未知字符在 `parse` 中被当作 Floor（内置关卡是固定的合法输入，未做运行时输入校验）。
- 仅 arm64 macOS（社区移植）或 x86-64 Linux（官方）；官方 Rattle 仍只支持 x86-64 Linux。
- **功能正确性还没有完全形式化**：
  - 已证明的是安全性（默认无 UB）、`dec` 的溢出/返回契约、`parse` 的计数初始化、`try_move`/`attempt`/`undo` 失败时状态不变、`reset`/`load` 后计数清零，以及各处 `#[total]`/`#[never_panics]`；
  - **尚未形式化**：箱子/目标数量守恒、每步移动/推箱对棋盘的精确影响、`is_won` 与“所有箱子在目标点”的等价性、`undo` 恢复的精确状态、`parse` 对任意输入的合法性、`load` 的 `level` 字段语义、IO 行为契约。
- `State::parse`/`render`/`is_won` 等循环函数只有 `#[never_panics]`，没有终止度量（不是 `#[total]`）；IO 函数为 `#[unconfined]`，无 `always io`/`ensures io` 契约。
- 这是演示项目，非生产代码；社区移植版非 Anthropic 官方产物。
