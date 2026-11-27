# AGENTS.md 加载顺序与优先级（本机实测记录）

## 可以看到或测试agent启动时，父项目的agent.md有没有加载吗？


要确认父项目的 `AGENTS.md` 是否被成功加载，主要有以下几种可靠的方法，你可以根据需要选择：

### 🖥️ 方法一：使用 `--print-logs` 标志（最直接，内置功能）
这是 OpenCode 自带的内置调试功能，无需安装任何插件，非常适合快速排查。

在终端中运行以下命令，它会将详细的加载日志输出到 `debug.log` 文件中：
```bash
opencode run --print-logs '你的测试提示词' 2>debug.log
```
然后，在 `debug.log` 文件中搜索 `AGENTS.md` 或 `config loaded` 等关键词，就能看到 OpenCode 具体加载了哪些配置文件。

### 💡 理解加载逻辑：父项目的 `AGENTS.md` 是如何被加载的
为了更准确地验证，了解 OpenCode 的加载规则会很有帮助：

1. **向上遍历**：OpenCode 在启动时，会**从当前工作目录开始，向上逐级遍历直到项目根目录（或主目录）**，并加载路径上遇到的每一个 `AGENTS.md` 文件。
2. **动态发现**：在运行过程中，当 Agent 读取或列出一个**子目录**时，OpenCode 还会**动态地**将该子目录到当前工作区之间所有**尚未加载**的 `AGENTS.md` 文件注入到当前会话历史中，且每个文件在单次会话中仅注入一次。
3. **优先级**：在同一个目录下，`AGENTS.md` 的优先级高于 `CLAUDE.md`。如果两者同时存在，只有 `AGENTS.md` 会被使用。


---

## 一、结论速览

本会话（工作目录 `...\test2\test3`）**启动时**共加载 **4 个** instruction 文件（全局那个后来被删掉，现在实际剩 3 个）：

| # | 文件 | 内容 | 结果 |
|---|------|------|------|
| 1 | `C:\Users\19215\.config\opencode\AGENTS.md` | 全局1 | ✅ 已加载（会话中热更新注入）→ 后已删除 |
| 2 | `...\test2\test3\AGENTS.md` | 贾维斯 | ✅ 已加载（最初注入，列表首位） |
| 3 | `...\test2\AGENTS.md` | 钢铁侠 | ✅ 已加载（最初注入，列表次位） |
| 4 | `...\test\AGENTS.md` | 小Q / 小A | ✅ 已加载（最初注入，列表末位） |
| — | `C:\Users\19215\AppData\Roaming\opencode\AGENTS.md` | 全局2 | ❌ **未加载**（该目录不是 OpenCode 配置目录）→ 已删除 |

关键点四条：

1. **加载顺序**：全局文件**最先**，然后从当前工作目录**向上**逐级（近 → 远）。
2. **没有"优先级覆盖"**：OpenCode 只做**文本拼接**，官方明确写「does not resolve conflicts between them」，冲突由模型自行判断。
3. **只有一处全局位置**：`~/.config/opencode/AGENTS.md`，`%APPDATA%\opencode` 无效。
4. **没有官方命令直接列出**"本次注入了哪些文件"，但可查日志（见第五章）。

---

## 二、官方加载规则（<https://opencode.ai/docs/rules>）

### 2.1 作用范围

> Place `AGENTS.md` in the directory where its guidance should apply. OpenCode loads the global file followed by every `AGENTS.md` from the current workspace directory toward the home directory. For workspaces outside the home directory, it stops at the project root.

- 全局文件**先**加载；
- 之后从**当前工作目录**开始，沿目录树**向 home 方向逐级向上**加载；
- 工作目录在 home 之外（本项目就是：`D:\` 不在 `C:\Users\19215` 下）时，**到项目根为止**（本项目根 = git 顶层 `D:/aicode/learnnote`）。

### 2.2 官方示例（原样摘录）

```text
~/.config/opencode/AGENTS.md
~/code/my-project/AGENTS.md
~/code/my-project/packages/AGENTS.md
~/code/my-project/packages/web/AGENTS.md  ← current workspace
```

四个文件全部加载，拼接顺序为：

```text
~/.config/opencode/AGENTS.md      ← 全局，最先
packages/web/AGENTS.md            ← 当前目录，第二（最近）
packages/AGENTS.md                ← 第三
AGENTS.md                         ← 项目根，最后（最远）
```

注意顺序：**全局在最前，其余"由近到远"**——不是"由远到近"。

### 2.3 注入到模型的完整顺序

```text
1. Agent 或 Provider 的 system prompt
2. Code Mode 工具说明（启用时）
3. MCP server / reference / skill 说明
4. 全局与项目 AGENTS.md，然后是 config 里 instructions 配置的文件
5. 内置日期与环境信息
6. 通过 API 传入的会话级 instruction
```

即：AGENTS.md 位于 **system prompt 之后、环境信息之前**。`opencode.json` 里 `instructions` 数组配置的文件**排在所有 AGENTS.md 之后**，按数组顺序加载。

### 2.4 其他相关规则

| 规则 | 说明 |
|------|------|
| CLAUDE.md 兜底 | 某目录没有 `AGENTS.md` 时，读该目录的 `CLAUDE.md`；全局同理退到 `~/.claude/CLAUDE.md`。**同目录 AGENTS.md 永远优先**，软链只加载一次 |
| 工作区之下的文件 | **懒加载**：读到某子目录的文件时才加载该路径上的 AGENTS.md，**就近优先（nearest-first）**并去重 |
| 运行中修改 | 向上发现的 AGENTS.md 改了会在下一次请求前**自动热更新**（追加为 instruction update） |
| 已加载的嵌套文件修改 | 不会自动重新加载，需新开 session |
| 关闭开关 | `OPENCODE_DISABLE_PROJECT_CONFIG=1` 跳过项目级（全局仍生效）；`OPENCODE_DISABLE_CLAUDE_CODE_PROMPT=1` 跳过所有 CLAUDE.md |

---

## 三、本机实测记录（7 个案例）

### 3.1 例 1｜全局：`~/.config/opencode/AGENTS.md`

```md
# AGENTS.md

回答问题时叫自己全局1
```

- 创建于会话进行中，**立即被识别**；
- 注入方式：`New instructions apply from: C:\Users\19215\.config\opencode\AGENTS.md`，作为「instruction update」**追加到已有指令之后**；
- 结论：全局位置有效，且**支持热更新**；
- 后续该文件被删除，下一次请求前收到 `The instructions from ... no longer apply.`——**删除同样实时生效**（见 3.6）。

### 3.2 例 2｜最近一层：`...\test2\test3\AGENTS.md`

```md
# AGENTS.md

回答问题时叫自己贾维斯
```

- 会话启动时注入，且在所有指令块中**排第一**；
- 结论：当前工作目录的文件最先被加载（紧跟全局之后）。

### 3.3 例 3｜中间层：`...\test2\AGENTS.md`

```md
# AGENTS.md

回答问题时叫用户钢铁侠
```

- 会话启动时注入，排在 `test3` 之后；
- 结论：父目录逐级向上，位置紧随更近的一层。

### 3.4 例 4｜最远一层：`...\test\AGENTS.md`

```md
# AGENTS.md

回答问题时，称呼用户为小Q，称呼自己为小A
```

- 会话启动时注入，排在最后；
- 结论：越远的目录，位置越靠后。

### 3.5 例 5｜反例：`%APPDATA%\opencode\AGENTS.md`（未生效）

```md
# AGENTS.md

回答问题时叫自己全局2
```

- `C:\Users\19215\AppData\Roaming\opencode` 目录原本**不存在**（创建文件时一并新建）；
- 创建后**没有任何注入记录**，本轮只出现「全局1」，没有「全局2」；
- 结论：Windows 上 OpenCode 的全局配置目录是 **`~/.config/opencode`**（遵循 XDG，可用 `$XDG_CONFIG_HOME` 覆盖），**不是** `%APPDATA%\opencode`。该文件是死文件，可删除。

### 3.6 例 6｜删除全局文件：指令撤销也实时生效

把 `~/.config/opencode/AGENTS.md` 删掉后，下一次请求前上下文里出现：

```text
The instructions from C:\Users\19215\.config\opencode\AGENTS.md no longer apply.
```

- 对应官方说明：「Removing every ambient `AGENTS.md` tells the session that the previous ambient instructions no longer apply.」
- 结论：**增、改、删**三种操作都会在会话中即时同步，无需重开会话（仅限"向上发现"的文件；工作区之下的嵌套文件改动不会被自动检测）。

### 3.7 例 7｜反例补充：无效位置的删除没有产生任何事件

`%APPDATA%\opencode\AGENTS.md` 删除后**没有任何** instruction 变更记录——因为它从未进入加载链路，删了自然也不会有"失效"通知。这从反面再次证明它不在发现范围内。

### 3.8 本会话实际装配结果

```text
1. system prompt（含工具说明、skill 索引）
2. test3\AGENTS.md      → 贾维斯
3. test2\AGENTS.md      → 钢铁侠
4. test\AGENTS.md       → 小Q / 小A
5. 日期与环境信息
6. [会话中热更新] ~/.config/opencode/AGENTS.md → 全局1
7. [会话中撤销]   同一路径 → no longer apply
```

---

## 四、优先级到底怎么看

### 4.1 官方定义：没有优先级，只有拼接顺序

> OpenCode combines the files and **does not resolve conflicts** between them.

所以严格说**不存在"就近覆盖"的机制**。所有文件的内容都会原样进入上下文，顺序只影响两点：模型看到的位置，以及（很弱的）近因效应。

### 4.2 实践中"就近优先"是怎么产生的

以本会话的冲突为例：

| 指令来源 | 冲突内容 |
|---|---|
| `test3` | 自称「贾维斯」 |
| `test` | 自称「小A」、称用户「小Q」 |
| `test2` | 称用户「钢铁侠」 |
| 全局1 | 自称「全局1」 |

实际执行结果是：**自称贾维斯、称用户钢铁侠**。

原因不是"覆盖"，而是：

1. **越近的文件越具体**——`test3` 是当前工作目录，写它的人意图最明确；
2. **位置靠前**——`test3`/`test2` 在全局1 之前进入上下文；
3. 全局文件按文档定位只是"到处都适用的兜底默认值"，与具体项目冲突时应让位。

> ⚠️ 修正：早前答复里说的"就近覆盖 / 优先级更高"是对**结果**的通俗描述，机制上 OpenCode **不做覆盖**，理解成"越近越具体、越应当被遵守"更准确。

### 4.3 所以写文件时的策略

- 想**全局兜底**（所有项目通用风格）→ 写 `~/.config/opencode/AGENTS.md`；
- 想**本仓库统一**→ 写项目根 `AGENTS.md`；
- 想**只对某个子目录生效**→ 写该子目录的 `AGENTS.md`，别在根文件里写冲突规则；
- **不要故意制造冲突**：因为没有覆盖机制，冲突只会让模型自行猜测，行为不可控。

---

## 五、如何"直接看到"加载了哪些 AGENTS.md

**结论先说：没有官方命令或界面能直接列出"本次注入了哪几个文件"。** 但有三条实测可行的路径，其中日志最权威、可回溯。

### 5.1 首选：查服务端日志（实测有效）

服务端会为**每个被发现的指令文件**建立文件监听，日志里留痕：

```powershell
$log = "$env:USERPROFILE\.local\share\opencode\log\opencode.log"
Select-String $log -Pattern 'message="watcher (subscribe|started)" path="[^"]*AGENTS\.md"' |
  ForEach-Object { $_.Line } | Select-Object -Last 8
```

本项目本会话启动时（时间戳 `07:54:22`）的真实输出：

```text
watcher subscribe  path="C:\Users\19215\.config\opencode\AGENTS.md"
watcher subscribe  path="D:\aicode\learnnote\test\test2\test3\AGENTS.md"
watcher started    path="D:\aicode\learnnote\test\test2\test3\AGENTS.md"
watcher subscribe  path="D:\aicode\learnnote\test\test2\AGENTS.md"
watcher started    path="D:\aicode\learnnote\test\test2\AGENTS.md"
watcher subscribe  path="D:\aicode\learnnote\test\AGENTS.md"
watcher started    path="D:\aicode\learnnote\test\AGENTS.md"
watcher subscribe  path="D:\aicode\learnnote\AGENTS.md"
```

| 路径 | subscribe | started | 含义 |
|---|---|---|---|
| `~/.config/opencode/AGENTS.md` | ✅ | ✅ | 全局，已加载 |
| `test3\AGENTS.md` | ✅ | ✅ | 已加载（最近） |
| `test2\AGENTS.md` | ✅ | ✅ | 已加载 |
| `test\AGENTS.md` | ✅ | ✅ | 已加载（最远） |
| `learnnote\AGENTS.md`（项目根） | ✅ | ❌ 无 started | **文件不存在**，只被纳入发现范围 |

**判读规则**：

- 有 `started` → 文件真实存在并被加载；
- 只有 `subscribe` 没有 `started` → 路径被扫描到但文件不存在；
- 这也顺带证实：扫描**确实一路走到项目根** `D:\aicode\learnnote`（git 顶层），只是那里没文件。

注意事项：日志是追加写的，一个 `opencode.log` 混着所有项目/会话，按 `Select-Object -Last N` 或时间戳截取即可；需要更细粒度时用 `opencode --log-level debug` 启动。

### 5.2 次选：直接问 agent

注入内容就在模型上下文里，开头是这种块：

```text
Instructions from: D:\aicode\learnnote\test\test2\test3\AGENTS.md
```

- 优点：零成本、能读到实际生效的文本；
- 缺点：属**模型自述**而非机器保证，且只能反映"它这一侧看到的"，看不到被跳过或读取失败的文件。

### 5.3 兜底：静态扫描 + 规则推导

```powershell
# 1. 列出所有存在的 AGENTS.md
Get-ChildItem -Path D:\aicode\learnnote -Filter AGENTS.md -Recurse -Force |
  Select-Object -ExpandProperty FullName

# 2. 确认全局位置
Test-Path "$env:USERPROFILE\.config\opencode\AGENTS.md"     # 有效位置
Test-Path "$env:APPDATA\opencode\AGENTS.md"                 # 无效位置

# 3. 确认 CLAUDE.md 兜底是否存在（本项目全部为 none）
@("D:\aicode\learnnote\CLAUDE.md","D:\aicode\learnnote\test\test2\test3\CLAUDE.md") |
  ForEach-Object { "$_ : $(Test-Path $_)" }
```

按"全局 → 当前目录 → 逐级向上到项目根"套规则推导。缺点是推的是"**应该**加载什么"，不是"**实际**加载了什么"。

### 5.4 这些地方看着能看，其实不行（已逐个实测）

| 方式 | 结果 |
|---|---|
| `opencode debug config` | 只列**配置文件**（opencode.json 等）来源，不含 AGENTS.md |
| `opencode session export <id>` | 只有对话记录，**没有 system prompt**，搜不到 `Instructions from` |
| `opencode api get /api/session/{id}/context` | 同样只有消息流水 |
| `opencode api get .../instructions/entries` | 只返回"通过 API 注入"的条目，与自动发现的 AGENTS.md 无关 |
| `opencode api get /api/session/{id}/environment` | 返回 404 |
| TUI 界面 | 无此面板 |

### 5.5 想主动验证"有没有生效"

改一行指令 → 看下一次回复前是否出现 `New instructions apply from: <路径>`（热更新）；删除 → 看是否出现 `no longer apply`（见 3.6）。这是最直接的 A/B 实验。

---

## 六、一句话总结

> AGENTS.md 的加载是「**全局最先 → 当前目录最近 → 逐级向上到项目根**」的**顺序拼接**，而不是**优先级覆盖**；
> 全局只有一个位置 `~/.config/opencode/AGENTS.md`，其余同名目录（如 `%APPDATA%\opencode`）无效；
> 冲突时不报错、不覆盖，只靠"越近越具体"来让模型自行取舍；
> 想知道**实际**加载了哪些，查 `opencode.log` 里的 `watcher started`（有 started = 文件存在且已加载）。
