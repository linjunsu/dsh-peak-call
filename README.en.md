<div align="right"><a href="README.md">简体中文</a> | <b>English</b></div>

# dsh-peak-call

**A hand-off spec: how to shape DeepSeek V4 API requests so the model lands on its
strongest trajectory.**

Not a library, not an SDK, no code. Just a rules file — hand it to a colleague, or to a
colleague's AI agent, and they'll know how to change their calling code.

## The core file

**[`AGENTS.md`](AGENTS.md)** — that's the deliverable. Rules come in two tiers:

- **H rules (hard)** — break them and you get an error or visibly derailed behavior
- **T rules (trajectory)** — break them and nothing errors, but you don't get the strongest
  trajectory

Plus exact schemas, a self-check method, measured data, and an explicit statement of what
has *not* been verified.

`minimal-surface.json` is the same schema in machine-readable form.

> **Note:** `AGENTS.md` is currently written in Chinese. An English translation is planned —
> open an issue if you need it sooner. The JSON schemas in it are language-neutral and
> directly usable either way.

## How to use it

**For a person:** send them the repo link and tell them to read `AGENTS.md`.

**For an agent:** drop `AGENTS.md` into the project root. Most coding agents (Claude Code,
Cursor, Cline, Codex, …) automatically read a root-level `AGENTS.md` as project rules, so
there's nothing else to explain.

Or just paste the whole file into a conversation and say "rewrite the calling code to follow
this spec."

## Why this is needed

Same weights, same endpoint, same question — **the shape of the request decides which path
the model takes.**

DeepSeek V4 was RL-trained on the request surface used by DeepSeek Harness's `minimal`
preset: a 46-character system prompt plus two tools. Give it that surface and it walks the
path it was trained on. Give it an unfamiliar catalog of dozens of tools and it falls back
to generic-assistant behavior.

Measured on the official endpoint, same `deepseek-v4-pro`:

| First-request tool catalog | Strongest-trajectory hits | Reasoning length |
|---|---|---|
| Minimal two-tool pair | **4/4 · 6/6 · 5/5** | 14–46 tokens |
| Standard 61-tool catalog | **0/4** | 82–137 tokens |

The difference is visible at a glance:

```
✅  We need inspect repo. Need find circular dependencies. Need list any. Let's start.
❌  The user wants me to check a repository for circular dependencies. Let me first explore...
```

Note the strongest tier reasons **less**, not more — it goes straight to acting instead of
circling. Don't read "thinks longer" as "performs better."

## The trap most people hit

When an assistant turn contains `tool_calls`, putting it back into `messages` **requires**
carrying its `reasoning_content`, or you get a hard 400:

```
The `reasoning_content` in the thinking mode must be passed back
```

This is **the exact opposite of the DeepSeek R1 era** (R1 required stripping it before
sending back). A lot of existing code and tutorials still use the old pattern and will error
out on V4.

Plain-text turns (no `tool_calls`) were measured to succeed without it, but the spec
recommends **always carrying it back** — mandatory with tool calls, harmless without, and it
lets the model see its own prior reasoning. See H1 in `AGENTS.md` for the exact boundary.

## Limitations

`AGENTS.md` has a full "don't over-extrapolate" section. In short:

- The spec measures **wording register**, not task accuracy. "Register corresponds to
  capability" is a reasonable inference but **has not been validated against a benchmark**.
- The effect is mainly on **`deepseek-v4-pro`**. `deepseek-v4-flash` already prefers this
  register, so the marginal gain there is small.
- The fingerprint changes with model versions and needs recalibrating after a generation
  change.

## Prerequisite

All of this assumes the endpoint returns full-parameter original weights. If you go through
a relay, verify first that it hasn't been swapped for a distilled or quantized build — no
amount of request shaping will get this trajectory out of a wrapper.

Checker: **[dsh-relay-check](https://github.com/linjunsu/dsh-relay-check)**

## Provenance

The system prompt and tool schemas are taken from the public source of the `minimal` preset
in [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) (MIT).
Two days before the V4 Pro stable release, that repository landed a commit titled
`fix(preset): align minimal agent with RL composition` — aligning the preset with the agent
composition used during RL training. That is the mechanistic basis for this spec.

## License

[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE) © linjunsu

---

<sub>Keywords: DeepSeek V4 API best practices · peak performance · RL training distribution ·
minimal preset · reasoning_content round-trip · deepseek-v4-pro · prompt surface · agent
tool schema · DeepSeek 调用规范 · 最强性能</sub>
