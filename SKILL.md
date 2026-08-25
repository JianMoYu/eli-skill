---
name: eli
description: Create a dead-simple visual HTML explainer for a topic at one of four audience levels — ELI5 (young child), ELI12 (middle school), ELI18 (high school graduate / college freshman), or ELI25 (working professional). Use when the user invokes $eli, or asks to "explain like I'm N", "explain to a N-year-old", or for a picture explainer.
license: MIT
agent_created: true
---

# ELI — Visual Explainer

## Overview

Create a single self-contained HTML visualization that explains a topic to a specific audience level with no prior knowledge. Use big, clear pictures and few words — text density scales with the level (see Levels); prefer simple diagrams, concrete analogies, and inline SVG/CSS/JS. Keep the mental model accurate and omit external dependencies.

## Research

Decide whether to search before generating:

- **Stable, textbook-level topics** (basic science, timeless mechanisms) → rely on model knowledge; skip search.
- **Time-sensitive or factual topics** (prices, versions, recent events, statistics) → search the web first, then generate.
- **Controversial or fast-moving topics** → search and follow current consensus; prefer verified sources over priors.

Accuracy first: never state numbers, dates, or claims as fact without checking when the topic is time-sensitive.

## Determining the Level

Identify the audience level from the user's request:

- "ELI12" / "explain like I'm 12" → **ELI12**
- "ELI18" / "explain like I'm 18" → **ELI18**
- "ELI25" / "explain like I'm 25" → **ELI25**
- "ELI5" / "explain like I'm 5" → **ELI5**

If no level is given, do **not** default to ELI5. Infer the most suitable level from the user: their wording, terminology, question depth, and any profile or history the agent holds. A curious adult learning a new field is usually best served by **ELI18** (or **ELI12** for a first intro); reserve **ELI5** for genuinely naive or explicitly playful requests.

If the topic itself is absent, ask for it before proceeding. If the level still cannot be inferred with confidence, ask a one-line question ("给几岁的人讲？ELI5 / 12 / 18 / 25") rather than guessing.

## Levels

Adjust vocabulary, diagram complexity, depth, and word count to match the level. A more advanced level implies more correct technical terms, more structured logic, and richer background context — while still staying visual and self-contained. ELI5 keeps minimal text (one idea per picture); ELI25 may use tables, numbers, and denser prose.

### ELI5 — young child

- **Audience:** a young child with zero prior knowledge.
- **Style:** playful, very simple words, short sentences, everyday comparisons.
- **Goal:** grasp the core idea with zero jargon.
- **Diagrams:** one big, concrete picture per idea; skip abstractions; use familiar objects.

### ELI12 — middle school student

- **Audience:** a middle school student.
- **Style:** clear, structured, and logical; introduce basic terminology and simple facts.
- **Goal:** understand how things work without heavy math or advanced theory.
- **Diagrams:** labeled step-by-step flows; introduce basic named parts.

### ELI18 — high school graduate / college freshman

- **Audience:** a high school graduate or college freshman.
- **Style:** high-school depth; correct technical terms, clear logic, and background context.
- **Goal:** grasp the real mechanisms, trade-offs, and science behind a subject.
- **Diagrams:** mechanisms, cause-and-effect chains, and trade-off comparisons.

### ELI25 — working professional / expert

- **Audience:** a working professional or expert.
- **Style:** professional, precise, and nuanced; include edge cases, data, and deep analysis.
- **Goal:** master the complete, practical reality of a complex topic.
- **Diagrams:** accurate models, data-backed charts, and edge-case callouts.

## Output

Produce one self-contained HTML file. Requirements:

- Inline CSS, SVG, and vanilla JS only — no external JS/CSS/fonts/CDN.
- Big, legible visuals; let the pictures carry the explanation. Text density scales with level.
- Progressive disclosure: lead with the big picture, tuck detail behind `<details>/<summary>` or click-to-reveal so the page stays scannable at every level.
- Visual scale, word count, and terminology must match the selected level.
- Keep the mental model correct; simplify, never mislead.

## Presentation

Present the finished visualization to the user, then invite follow-up: they can ask about any part in more detail, request a different angle or analogy, or re-run at another level (e.g. "ELI18 再讲一遍").
