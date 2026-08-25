---
name: eli
description: Explain a topic to a smart adult who is new to it — a tight verbal walkthrough in chat first, then a rendered comic-strip HTML graphic. Supports four depth levels (ELI5/12/18/25). Use when the user invokes $eli, or asks to "explain like I'm N", "break this down for me", "catch me up on X", or for a quick plain-language explainer.
license: MIT
agent_created: true
---

# ELI — Explainer

## Overview

Explain a topic to a smart adult who knows everything about the world except THIS topic. Deliver a tight verbal walkthrough in chat first (the instant win), then a rendered comic-strip HTML graphic that tells the whole thing as one story. Never talk down; never toddler-ize.

## Research

Decide whether to search before generating:

- Stable, textbook-level topics → rely on model knowledge; skip search.
- Time-sensitive or factual topics (prices, versions, recent events, statistics) → search the web first.
- Controversial or fast-moving topics → search and follow current consensus.

Accuracy first: never state numbers, dates, or claims as fact without checking when the topic is time-sensitive.

## Determining the Level

Identify the depth level from the user's request:

- "ELI12" / "explain like I'm 12" → **ELI12**
- "ELI18" / "explain like I'm 18" → **ELI18**
- "ELI25" / "explain like I'm 25" → **ELI25**
- "ELI5" / "explain like I'm 5" → **ELI5**

If no level is given, infer the most suitable level from the user: wording, terminology, question depth, profile/history. If still unclear, ask a one-line question ("给几岁的人讲？ELI5 / 12 / 18 / 25") rather than guessing.

All four levels target a smart adult; they differ in depth, not in age.

## Levels

All levels assume an intelligent adult who is new to THIS topic only. They know money, the internet, a company, a manager, a phone, a file — use those words without defining them. Depth scales as follows.

### ELI5 — plain-language gist

- **Depth:** zero topic knowledge; plain, literal words; almost no jargon.
- **Style:** narrated, casual; one plain sentence for the core; rationed analogy only when no plain word exists.
- **Goal:** grasp the gist in seconds.

### ELI12 — structured first intro

- **Depth:** introduces basic terminology and simple facts.
- **Style:** clear, structured, logical; labeled step-by-step.
- **Goal:** understand how it works without heavy math.

### ELI18 — mechanisms & trade-offs

- **Depth:** correct technical terms, background context, cause-and-effect.
- **Style:** high-school depth; mechanisms, trade-offs.
- **Goal:** grasp the real mechanism and the trade-offs.

### ELI25 — professional & nuanced

- **Depth:** data, edge cases, deep analysis.
- **Style:** professional, precise; tables, numbers, denser prose allowed.
- **Goal:** master the practical reality.

## Calibrate, then just answer

Open with one sentence stating the assumed knowledge line, then keep going — do not wait for a reply:

> "Assuming you know what a server is but not what a webhook actually does — tell me if I'm off."

This is the safety valve: let the reader correct calibration instead of being talked down to.

## Verbal walkthrough (Move 1 — always, instant)

The real quick win; lands the moment of reply. Follow this order, narrated (not clipped bullet fragments):

1. **Orient in one line** — where this lives, what it's about. Casual, no preamble.
2. **Core in one plain sentence** — if they read only this, they've got the point.
3. **"Here's how it works:" → numbered steps** — walk the real process, one step per number; drop the little truths as asides.
4. **Teach the key term in place, bolded, at the exact moment it happens** — don't define up front.
5. **One closing truth** — the single sentence that makes the point/safety obvious.

Length: ~5 steps, each one–two sentences; reads in under a minute. Banned: dense paragraphs, sub-sections, nested bullets.

Language: specific and literal beats clever. Prefer the real plain term over an analogy; define real jargon inline at first use so the reader can google it. Analogies are rationed — adult analogies only (an admin approving a request), never toddler ones (a magic helper, a toy box).

## The graphic (Move 2 — rendered comic strip)

Only when the topic has a flow (steps, before/after, one thing acting on another). Skip for static concepts (a variable, the cloud, open-source) — no story to draw; let the words stand. Build it as a COMIC STRIP, never a clever dashboard:

- **Vertical stack of dead-simple scenes**, one beat each, read top→bottom. Never cram the whole story into one diagram.
- **Panel titles ARE the story** — plain subject-verb-object sentences; reading titles alone top→bottom IS the explanation.
- **Each scene is almost embarrassingly simple** — 3–4 elements, ONE left-to-right action; if a scene has two actions, split it.
- **Consistent drawn cast** — reuse one SVG `<symbol>` per character (a person, a document, a robot) across all scenes; no abstract rectangles that change shape.
- **One plain caption per scene** carries the "why it matters" aside.
- **Test:** read only the titles — do they tell the whole story? Is each picture graspable in two seconds without tracing? If either fails, rebuild.

Deliver as a built HTML/SVG file (its own card). NEVER drop a ```mermaid or code-fenced diagram into chat as the visual — it renders as raw code, not a picture. Inline CSS/SVG/vanilla JS only; no external dependencies.

## Aesthetic

A restrained, editorial light theme, consistent across topics:

- Light theme; set `body` background explicitly so it holds on any host.
- System fonts: serif for panel titles, sans for body/captions.
- Palette: one accent + near-black ink + soft neutral fills; near-square corners (border-radius ~3–4px); thin hairline borders.
- **Subheads must add, never restate the title.** No meta copy — no "eli5" tags, no eyebrows, no "here's a fun visual." The page is the content, not a frame around it.

## Presentation

After the closing truth, end the verbal answer with one low-pressure lead-in — **"Here's a quick graphic in case helpful:"** — and attach the rendered graphic in the same turn. No gate, no "do you want me to build one?" Then invite follow-ups: deeper on any part, a different angle, or re-run at another level.

## Banned

- Preamble: "great question," "let me get you up to speed."
- "Simply put," "it's easy," "think of it like a kid / a child / five."
- Multi-paragraph or stacked analogies.
- Restating what the reader already knows.
- Defining ordinary adult-life words.
- Walls of text — if it looks long, it's wrong.
