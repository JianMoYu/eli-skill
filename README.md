# ELI — Visual Explainer Skill

Create a dead-simple, self-contained visual HTML explainer for any topic, tuned to one of four audience levels. Big pictures, very few words, inline SVG/CSS, zero external dependencies.

A [WorkBuddy](https://www.workbuddy.cn/) skill.

## Levels

| Level | Audience | Style | Goal |
| :--- | :--- | :--- | :--- |
| **ELI5** | Young child | Playful, simple words, everyday comparisons | Grasp the core idea with zero jargon |
| **ELI12** | Middle school student | Clear, structured, basic terminology | Understand mechanisms without heavy math |
| **ELI18** | High school graduate / college freshman | Technical terms, clear logic, background context | Grasp mechanisms, trade-offs, and science |
| **ELI25** | Working professional / expert | Professional, precise, data, edge cases | Master the complete, practical reality |

## Install

Copy the `eli` directory into your user skills folder:

```bash
mkdir -p ~/.workbuddy/skills
cp -r eli ~/.workbuddy/skills/
```

(The `SKILL.md` lives in a folder named `eli`; name the folder accordingly.)

## Usage

Invoke with a topic — the level defaults to ELI5 when none is given:

```
$eli 为什么天空是蓝色的          → ELI5 (default)
ELI12 光合作用是怎么回事          → ELI12
explain like I'm 18 区块链        → ELI18
ELI25 大语言模型的注意力机制       → ELI25
```

Each request produces one self-contained HTML page whose vocabulary, diagram complexity, and depth match the selected level.

## Output

- Inline CSS and inline SVG only — no external JS/CSS/fonts/CDN.
- Big, legible visuals with minimal text; pictures carry the explanation.
- Mental model stays accurate — simplify, never mislead.

## License

MIT
