<div align="right"><b>简体中文</b> | <a href="README.en.md">English</a></div>

# dsh-peak-call

**一份可移交的规格：怎么构造 DeepSeek V4 的 API 请求，才能让它跑在最强的那条轨迹上。**

不是库，不是 SDK，没有代码。就是一份规则文件——你把它丢给同事、或者丢给同事的 AI agent，
对方读完就知道自己的调用代码该怎么改。

> A hand-off spec for calling the DeepSeek V4 API in the shape its RL training actually
> used, so the model lands on its strongest trajectory. Rules only — no code, no
> dependencies, nothing to install.

## 核心文件

**[`AGENTS.md`](AGENTS.md)** —— 就是它。规则按两级分：

- **H 类（硬性）** —— 不遵守直接报错或让模型跑偏
- **T 类（轨迹）** —— 不遵守不报错，但拿不到最强轨迹

外加精确 schema、自检方法、实测数据、以及明确的边界声明。

`minimal-surface.json` 是同一份 schema 的机器可读版本。

## 怎么用

**给人：** 把仓库链接发过去，让他读 `AGENTS.md`。

**给 agent：** 把 `AGENTS.md` 放进项目根目录。多数编码 agent（Claude Code、Cursor、Cline、
Codex 等）会自动读取根目录的 `AGENTS.md` 作为项目规则，不需要你额外交代。

或者直接把整个文件粘进对话，说一句「按这个规格改调用代码」。

## 为什么需要这东西

同样的权重、同样的端点、同样的问题，**请求长什么样，决定模型走哪条路**。

DeepSeek V4 在 RL 训练时用的是 DeepSeek Harness `minimal` 预设那套请求面：一句 46 字符的
系统提示 + 两个工具。你给它这个面，它走训练出来的路子；给它一个几十工具的陌生大目录，它
退回通用助手的路子。

实测同一个官方端点、同一个 `deepseek-v4-pro`：

| 首轮工具表 | 最强轨迹命中 | 思维链长度 |
|---|---|---|
| Minimal 双工具 | **4/4 · 6/6 · 5/5** | 14–46 token |
| 61 工具标准目录 | **0/4** | 82–137 token |

差别是一眼可见的：

```
✅  We need inspect repo. Need find circular dependencies. Need list any. Let's start.
❌  The user wants me to check a repository for circular dependencies. Let me first explore...
```

注意最强那档**思维链反而更短**——它不绕圈子，直接进入行动。

## 最容易踩的一个坑

助手轮**带 `tool_calls`** 时，把它塞回 `messages` 必须带上 `reasoning_content`，否则直接 400：

```
The `reasoning_content` in the thinking mode must be passed back
```

这和 DeepSeek R1 时代**正好相反**（R1 要求丢弃后再回传）。网上大量现成代码和教程还是旧
写法，照抄会报错。

纯文本轮（不带 `tool_calls`）实测不回灌也能成功，但规格建议**一律回灌**——带工具时是硬性
要求，纯文本时无害，而且模型能看到自己上一轮的思维链。边界说明见 `AGENTS.md` 的 H1。

## 边界

`AGENTS.md` 里有完整的「别过度推论」一节，简要说：

- 规格量的是**措辞风格**，不是解题正确率。风格对应能力是合理推论，但**没有经过基准测试
  验证**。
- 效应主要在 **`deepseek-v4-pro`** 上。`deepseek-v4-flash` 本来就偏好这个语域，边际收益小。
- 指纹随模型版本变化，换代后需要重新校准。

## 前置条件

以上全部建立在「端点返回的是完整参数原版权重」之上。用中转站的话请先验证它没被换成蒸馏版
或量化版——请求面调得再对，套壳的上游也给不出这条轨迹。

检测工具：**[dsh-relay-check](https://github.com/linjunsu/dsh-relay-check)**

## 出处

系统提示与工具 schema 取自 [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)（MIT）
的 `minimal` 预设公开源码。该仓库在 V4 Pro 正式版发布前两天有一条 commit
`fix(preset): align minimal agent with RL composition`，即让该预设与 RL 训练时的
composition 对齐——这是本规格的机制依据。

## License

[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE) © linjunsu

---

<sub>关键词：DeepSeek V4 API 调用规范 · 最强性能 · RL 训练分布 · minimal 预设 · reasoning_content 回灌 · deepseek-v4-pro · DeepSeek API best practices · prompt surface · agent tool schema</sub>
