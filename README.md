# ELI — Visual Explainer Skill

Create a dead-simple, self-contained visual HTML explainer for any topic, tuned to one of four audience levels. Big pictures, very few words, inline SVG/CSS, zero external dependencies.

An [Agent Skill](https://agentskills.io/), usable by any agent that supports the SKILL.md format.

## Levels

| Level | Audience | Style | Goal |
| :--- | :--- | :--- | :--- |
| **ELI5** | Young child | Playful, simple words, everyday comparisons | Grasp the core idea with zero jargon |
| **ELI12** | Middle school student | Clear, structured, basic terminology | Understand mechanisms without heavy math |
| **ELI18** | High school graduate / college freshman | Technical terms, clear logic, background context | Grasp mechanisms, trade-offs, and science |
| **ELI25** | Working professional / expert | Professional, precise, data, edge cases | Master the complete, practical reality |

## Install

Copy the `eli` directory into your agent's skills folder:

```bash
# WorkBuddy
mkdir -p ~/.workbuddy/skills && cp -r eli ~/.workbuddy/skills/

# Claude Code
mkdir -p ~/.claude/skills && cp -r eli ~/.claude/skills/
```

(The `SKILL.md` lives in a folder named `eli`; name the folder accordingly.)

## Usage

Invoke with a topic. When no level is given, the agent infers the most suitable level from your wording and context:

```
$eli 为什么天空是蓝色的          → inferred
ELI12 光合作用是怎么回事          → ELI12
explain like I'm 18 区块链        → ELI18
ELI25 大语言模型的注意力机制       → ELI25
```

Each request produces one self-contained HTML page whose vocabulary, diagram complexity, and depth match the selected level.

## Output

- Inline CSS, SVG, and vanilla JS only — no external JS/CSS/fonts/CDN.
- Big, legible visuals; pictures carry the explanation. Text density scales with level.
- Progressive disclosure: lead with the big picture, tuck detail behind `<details>/<summary>` or click-to-reveal.
- Mental model stays accurate — simplify, never mislead.

## License

MIT
