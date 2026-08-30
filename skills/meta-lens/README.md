# meta-lens

A multi-perspective review skill for AI coding agents. Put on a single **persona lens** and have an isolated sub-agent inspect any artifact — a document, a design decision, a chunk of code, the conversation you just had. The lens **surfaces tensions and hands the decision back to you**; it deliberately does *not* propose fixes.

The point is to break out of your own frame. The main agent is the author (or accomplice) of whatever is being reviewed, so it can't see the artifact with fresh eyes. meta-lens spawns a separate sub-agent wearing a sharply-defined persona, and presents its output verbatim — `observation → tension → a question thrown back to you`.

## The six personas

| Lens | Alias | Sees | Best for |
|---|---|---|---|
| 吹毛求疵的 QA 工程师 | `qa` | 自洽性、规则与示例打架、边缘条件遗漏 | logical closure of rules/specs/code |
| 疲惫开发者 | `grump` | 心智负担、绝对化规则的反弹、文档冗余 | psychological cost of following the rules |
| 极简架构师 | `pruner` | 文件膨胀、职责混乱、抽象层级、形式与内容错配 | physical shape & structure |
| 接盘侠 | `heir` | 时间衰减、隐性约定、命名不达意、上下文丢失 | maintainability 6 months later |
| 领域怀疑论者 | `skeptic` | 前提假设漏洞、借用权威失真、数字无据、因果当相关 | whether the *premises* of an argument hold |
| 节俭 founder | `frugal` | endeavor 必要性、机会成本、sunk cost、与核心资产相关性 | whether the work is worth doing at all |

`skeptic` questions the reasoning *inside* the frame ("why do you say that?"); `frugal` steps outside it ("why do this at all?"). They're complementary.

## Usage

It's **user-invoked** — you decide when to put on a lens. Natural language is the main path:

- "戴上 QA 眼镜看一下我们刚才的 v2.3"
- "用极简架构师视角审视 SKILL.md"
- "疲惫开发者会怎么看这套反模式表"
- `/lens qa path/to/CLAUDE.md`

The **target** can be a file path, a quoted passage, "我们刚才的讨论", or a named artifact.

## What you get back

Each lens returns exactly this shape, ≤ 30 lines, no solutions:

```
👁 观察      — concrete observations, quoting the artifact
⚡ 张力 1/2  — 1–2 highest-leverage tensions, named
❓ 抛球      — an open question handed back to you
```

If a lens finds nothing worth raising, it says so explicitly rather than manufacturing a fake tension.

## Install

Clone into your agent's skills directory. For Claude Code:

```bash
git clone https://github.com/dreamlx/meta-lens.git ~/.claude/skills/meta-lens
```

For other agents, clone into wherever that agent loads skills from.

## Design notes

- [`SKILL.md`](SKILL.md) — the full spec: persona prompts, the sub-agent call template, and the isolation guarantees (the main agent never impersonates a persona; failures are reported, not silently patched).
- [`DESIGN.md`](DESIGN.md) — design decisions and the evolution path.
- [`feedback.md`](feedback.md) — accumulated usage feedback.
