# DeepSeek V4 请求构造规格

**面向读者：要写代码调用 DeepSeek V4 API 的 agent 或开发者。读完照做即可。**

目的：让请求落在模型 RL 训练时的分布内，从而拿到它最强的那条轨迹。同样的权重、同样的
端点，请求面不同，输出质量差别很大。

规则分两级：

- **H 类（硬性）** —— 不遵守会直接报错，或让模型明显跑偏。**必须遵守。**
- **T 类（轨迹）** —— 不遵守不会报错，但拿不到最强轨迹。**想要性能就遵守。**

---

## H 类：硬性约束

### H1 · 回灌 `reasoning_content`

把上一轮助手消息塞回 `messages` 时，带上它返回的 `reasoning_content` 字段。

**已实测的硬性场景：官方端点上，当该助手轮包含 `tool_calls` 时，不带就直接 400——**

```
The `reasoning_content` in the thinking mode must be passed back
```

```jsonc
// ✅ 正确
{
  "role": "assistant",
  "content": null,
  "reasoning_content": "We need inspect repo. Need find circular dependencies.",
  "tool_calls": [ /* ... */ ]
}

// ❌ 报 400（该轮带 tool_calls 时）
{ "role": "assistant", "content": null, "tool_calls": [ /* ... */ ] }
```

**实测边界：** 纯文本轮（助手消息没有 `tool_calls`）不回灌**不会**报错——在一个满血中转
上验证过成功。官方端点对纯文本轮是否同样宽松未验证。

**所以规则定为：一律回灌。** 带工具调用时是硬性要求，纯文本时无害，而且还有额外好处——
模型能看到自己上一轮的思维链，这是首轮语域能影响后续轮次的物理基础。

> **这一条和 DeepSeek R1 时代相反。** R1 要求把 `reasoning_content` 丢弃再回传，很多现成
> 代码和教程里还是旧写法。迁移老代码时优先检查这里。

### H2 · 工具表只能增，不能减

多轮之间不要把工具从表里拿掉。模型在第 N 轮调用过 `bash`，第 N+1 轮工具表里如果没有
`bash` 了，它会把整轮思考浪费在困惑上：

```
"Tool call malformed? I used bash but no such tool; available..."
"Oops bash tool not defined? We have pwsh."
```

要扩大工具表就用**超集**：保留已暴露过的工具，在后面追加新的。

---

## T 类：轨迹约束

### T1 · 系统提示保持极简

首轮系统提示就用这一句，**逐字不变，不要追加任何内容**：

```
You are a helpful software engineer assistant.
```

46 个字符。这是 DeepSeek Harness `minimal` 预设的原文，也是模型 RL 训练时见到的那句。

往里加角色设定、项目背景、行为守则，都会把请求推出训练分布。

### T2 · 首轮工具表只暴露 Minimal 双工具

首轮请求的 `tools` 只放 `bash` 和 `str_replace_editor`，schema 逐字使用下面「精确
schema」一节的内容。

**这是影响最大的一条。** 实测同一个官方端点、同一个模型：

| 首轮工具表 | 最强轨迹命中 |
|---|---|
| Minimal 双工具 | **4/4 · 6/6 · 5/5** |
| 61 个工具的标准目录 | **0/4** |

### T3 · 后续轮次保留引导工具对

第二轮开始可以追加工具，但**不要整表替换**——把 `bash` 和 `str_replace_editor` 继续留在
表里（这也是 H2 的要求）。

### T4 · 不要注入大块上下文

不要往请求里塞：项目说明书摘要、技能/工具目录清单、运行时环境快照、长篇 few-shot。

这些内容会稀释用户提问在 prompt 里的占比，把注意力从任务上带走。需要背景信息时，让模型
**用工具自己去读**，而不是预先灌进去。

### T5 · `reasoning_effort` 用 `max`

```jsonc
{ "reasoning_effort": "max" }
```

### T6 · 任务描述优先用英文

实测同一端点、同一请求面：英文任务命中 6/6，中文任务 2/5。中文不是不能用，但命中率天然
偏低。

### T7 · 不要靠 `max_tokens` 卡输出

用适配器默认值即可。把首轮 `max_tokens` 压到很小（例如 1024）**没有效果**——实测 0/5，
且有截断风险。工具表才是起作用的那个变量。

---

## 精确 schema

首轮请求的完整形状。`tools` 部分逐字使用，改动会让轨迹失效。

```json
{
  "model": "deepseek-v4-pro",
  "reasoning_effort": "max",
  "messages": [
    { "role": "system", "content": "You are a helpful software engineer assistant." },
    { "role": "user", "content": "<英文任务描述>" }
  ],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "bash",
        "description": "Run commands in a bash shell\n* When invoking this tool, the contents of the \"command\" parameter does NOT need to be XML-escaped.\n* You don't have access to the internet via this tool.\n* You do have access to a mirror of common linux and python packages via apt and pip.\n* State is persistent across command calls and discussions with the user.\n* To inspect a particular line range of a file, e.g. lines 10-25, try 'sed -n 10,25p /path/to/the/file'.\n* Please avoid commands that may produce a very large amount of output.\n* Please run long lived commands in the background, e.g. 'sleep 10 &' or start a server in the background.",
        "parameters": {
          "type": "object",
          "properties": {
            "command": {
              "type": "string",
              "description": "The bash command to run. Relative path is preferred in the command."
            }
          },
          "required": ["command"]
        }
      }
    },
    {
      "type": "function",
      "function": {
        "name": "str_replace_editor",
        "description": "Custom editing tool for viewing, creating and editing files\n* State is persistent across command calls and discussions with the user\n* If `path` is a file, `view` displays the result of applying `cat -n`. If `path` is a directory, `view` lists non-hidden files and directories up to 2 levels deep\n* The `create` command cannot be used if the specified `path` already exists as a file\n* If a `command` generates a long output, it will be truncated and marked with `<response clipped>`\n\nNotes for using the `str_replace` command:\n* The `old_str` parameter should match EXACTLY one or more consecutive lines from the original file. Be mindful of whitespaces!\n* If the `old_str` parameter is not unique in the file, the replacement will not be performed. Make sure to include enough context in `old_str` to make it unique\n* The `new_str` parameter should contain the edited lines that should replace the `old_str`",
        "parameters": {
          "type": "object",
          "properties": {
            "command": {
              "type": "string",
              "enum": ["view", "create", "str_replace", "insert"],
              "description": "The commands to run. Allowed options are: `view`, `create`, `str_replace`, `insert`."
            },
            "path": {
              "type": "string",
              "description": "Absolute path to file or directory, e.g. `/repo/file.py` or `/repo`."
            },
            "file_text": {
              "type": "string",
              "description": "Required parameter of `create` command, with the content of the file to be created."
            },
            "insert_line": {
              "type": "integer",
              "description": "Required parameter of `insert` command. The `new_str` will be inserted AFTER the line `insert_line` of `path`."
            },
            "new_str": {
              "type": "string",
              "description": "Optional parameter of `str_replace` command containing the new string (if not given, no string will be added). Required parameter of `insert` command containing the string to insert."
            },
            "old_str": {
              "type": "string",
              "description": "Required parameter of `str_replace` command containing the string in `path` to replace."
            },
            "view_range": {
              "type": "array",
              "items": { "type": "integer" },
              "description": "Optional parameter of `view` command when `path` points to a file. If none is given, the full file is shown. If provided, the file will be shown in the indicated line number range, e.g. [11, 12] will show lines 11 and 12. Indexing at 1 to start. Setting `[start_line, -1]` shows all lines from `start_line` to the end of the file."
            }
          },
          "required": ["command", "path"]
        }
      }
    }
  ]
}
```

机器可读版本见 `minimal-surface.json`。

**你必须自己实现这两个工具。** 模型会真的调用它们，`bash` 要能执行命令，
`str_replace_editor` 要能按 `command` 分支读写文件。只把 schema 挂上去而不实现，模型第一
步就会卡住。

---

## 自检：怎么确认做对了

读响应里的 `reasoning_content`，看它的措辞。

**✅ 做对了** —— `need` 后面直接跟动词原形、**不带 `to`**，主语常省略：

```
We need inspect repo. Need find circular dependencies. Need list any. Let's start.
We need inspect repository. Need understand project. We'll list files.
Need inspect package.json and src tree.
```

**❌ 掉出去了** —— 通用助手腔：

```
The user wants me to check a repository for circular dependencies. Let me first explore...
Let me start by exploring the repository structure.
I'll explore the repository structure and check for circular dependencies.
```

**⚠️ 别被这个骗了** —— `We need **to** check…` 带 `to` 的写法几乎所有模型都会，**不算命中**。
判据是省略形式。

判定用正则（强信号，命中任一即可）：

```
/\bwe need (?!to\b)[a-z]/i
/(?:^|[.!?]\s+)need (?!to\b)[a-z]+/i
```

同一份请求跑 5–6 次数命中率。**这是概率性判据**，单次不命中不说明问题；稳定 0 命中才说明
请求面有问题。

---

## 实测依据

官方端点 `api.deepseek.com`，`deepseek-v4-pro`，英文任务，`reasoning_effort: max`：

| 条件 | 最强轨迹命中 | 思维链长度 |
|---|---|---|
| Minimal 双工具 | 4/4 · 6/6 · 5/5 | 14–46 token |
| 61 工具标准目录 | 0/4 | 82–137 token |
| Minimal 双工具 + 中文任务 | 2/5 | — |
| 首轮 `max_tokens: 1024` | 0/5 | — |

**注意思维链长度：最强轨迹反而更短。** 它不绕圈子，直接进入行动。别把「思考得久」当成
性能强的信号。

机制上的出处：DeepSeek Harness 官方仓库在 V4 Pro 正式版发布前两天有一条 commit——

```
fix(preset): align minimal agent with RL composition
```

即让 `minimal` 预设与 RL 训练时使用的 Agent Composition 对齐。本规格里的系统提示和工具
schema 全部取自该预设的公开源码（MIT）。

---

## 边界：别过度推论

以下几点没有验证，写代码时不要当成已知事实：

- **轨迹 ≠ 能力。** 上面量的全是**措辞风格**，不是解题正确率。「风格对应训练轨迹、轨迹
  对应能力」是一个合理但**未经基准测试验证**的推论。要证实需要在两种请求面下各跑一遍
  SWE-bench 之类的基准比分数。
- **锚定能延续几轮没有干净结论。** 样本量不足，且工具在表中的排列顺序可能也是变量，混杂
  未排除。
- **`deepseek-v4-flash` 本来就偏好这个语域**（61 工具下仍能命中），所以这套约束对 flash
  的边际收益小。**效应主要在 `deepseek-v4-pro` 上。**
- **指纹随模型版本变化。** DeepSeek 换代后，本规格的判据和 schema 都需要用官方端点重新
  校准。

---

## 前置条件：先确认端点是真的

以上全部建立在「端点返回的是完整参数的原版权重」之上。如果你用的是中转站，**先验证它没
有换成蒸馏版或量化版**——请求面调得再对，套壳的上游也给不出这条轨迹。

检测工具：<https://github.com/linjunsu/dsh-relay-check>
