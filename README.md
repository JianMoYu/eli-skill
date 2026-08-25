# ELI — Explainer Skill

Explain any topic to a smart adult who's new to it. A tight verbal walkthrough in chat first (the instant win), then a rendered comic-strip HTML graphic that tells the whole thing as one story. Inline SVG/CSS/JS, zero external dependencies.

## Levels

All four target a smart adult; they differ in depth, not age.

| Level | Depth | Style | Goal |
| :--- | :--- | :--- | :--- |
| **ELI5** | Zero topic knowledge | Plain, literal words; rationed analogy | Grasp the gist in seconds |
| **ELI12** | First structured intro | Clear, basic terminology, labeled steps | Understand how it works without heavy math |
| **ELI18** | Mechanisms & trade-offs | Technical terms, background context | Grasp the real mechanism and trade-offs |
| **ELI25** | Professional & nuanced | Data, edge cases, dense analysis | Master the practical reality |

## Install

### npx skills (recommended)

[Vercel's skills CLI](https://github.com/vercel-labs/skills) installs to any supported agent:

```bash
npx skills add JianMoYu/eli-skill --skill eli
```

Global, non-interactive (e.g. Claude Code + Codex):

```bash
npx skills add JianMoYu/eli-skill --skill eli -g -a claude-code -a codex -y
```

### Manual

Copy the `eli` directory into your agent's skills folder:

```bash
# WorkBuddy
mkdir -p ~/.workbuddy/skills && cp -r eli ~/.workbuddy/skills/

# Claude Code
mkdir -p ~/.claude/skills && cp -r eli ~/.claude/skills/
```

(The `SKILL.md` lives in a folder named `eli`; name the folder accordingly.)

## Usage

Invoke with a topic. When no level is given, the agent infers it from your wording and context:

```
$eli 为什么天空是蓝色的          → inferred
ELI12 光合作用是怎么回事          → ELI12
explain like I'm 18 区块链        → ELI18
ELI25 大语言模型的注意力机制       → ELI25
```

Each request yields a verbal walkthrough in chat, then (when the topic has a flow) a rendered comic-strip HTML graphic.

## Output

- Verbal walkthrough first; rendered graphic follows a beat later.
- Graphic is a vertical stack of dead-simple scenes (comic strip), not a clever dashboard.
- Panel titles read top→bottom as the whole story; each scene one action.
- Inline CSS/SVG/vanilla JS only — no external dependencies.
- Mental model stays accurate — simplify, never mislead.

## License

MIT
