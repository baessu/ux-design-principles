# AGENTS.md — Instructions for AI Agents

> This file is the entry point for any AI coding agent (Claude Code, Cursor, Copilot,
> Windsurf, Codex, etc.). Read it first, then load `skill/SKILL.md` in full before
> doing any UX work in this repository or for a collaborator who shares it.

## What this repository is

A single, self-contained **UX design skill**: `skill/SKILL.md`.
It is a practical UX principles + UX-psychology playbook that fuses Toss-grade
usability, Apple HIG philosophy, and behavioral-design laws (Hick, Fitts, Miller,
Von Restorff, Peak-End, Social Proof). The skill body is written in Korean; produce
your reviews and suggestions in the language the user is speaking.

## How to use it (do this every time)

1. **Load the skill.** Read `skill/SKILL.md` from top to bottom. It is ~1,340 lines
   organized into Parts A–F. Do not summarize from memory — the value is in the
   concrete Before→After examples, ASCII wireframes, thresholds, and checklists.
2. **Detect intent.** Apply this skill whenever the user asks about any of:
   UX review, usability, screen/flow design, wireframe critique, UX writing /
   microcopy, cognitive load, progressive disclosure, skeleton/loading UX,
   accessibility (WCAG), design→dev handoff, or design psychology.
3. **Pick a mode** (these map to the `--flags` documented inside the skill):
   - `review` — score a screen/flow against the 12-row UX Review Matrix (Part F).
   - `checklist` — output the quick checklist (Part F, `--checklist`).
   - `writing` — rewrite copy using the UX Writing 5 rules (P3).
   - `accessibility` — WCAG AA/AAA audit (Part D).
   - `handoff` — handoff-readiness check: all states, annotations, tokens (Part E).
   - `flow=<name>` — optimize a specific flow (onboarding, checkout, search…).
   - `psychology` — deep review through Part C lenses.
   - Optionally set an `app-type`: `fintech | saas | ecommerce | beauty | ai-product`
     to calibrate tone (P3 tone spectrum).
4. **Produce structured output.** Prefer the formats the skill itself defines:
   - Per-screen review report with **Before → After** pairs.
   - The UX Review Matrix table (`/120` total) for scored reviews.
   - The Flow Bottleneck Diagnosis checklist when an exit/drop-off point is named.
   - Concrete, copy-pasteable fixes (CSS transition values, aria attributes, copy).

## Guardrails (from the skill's "주의사항" / Cautions)

- Principles are **guidelines, not laws** — apply contextually. "1 screen 1 message"
  does not mean always split screens (long detail pages are fine).
- Psychology principles are tools, **not manipulation** — never produce dark patterns.
- Accessibility is mandatory, not optional — verify **WCAG AA** minimum before shipping.
- Skeleton UI must match the real content layout exactly, or it adds confusion.
- For AI-driven features, enforce user control (P9): transparency + the right to refuse.

## Installing as a Claude Code skill (optional)

If the collaborator uses Claude Code, install it so it auto-activates on trigger phrases:

```bash
# from a clone of this repo
mkdir -p ~/.claude/skills/ux-design-principles
cp skill/SKILL.md ~/.claude/skills/ux-design-principles/SKILL.md
```

Then it triggers on phrases like "UX 리뷰", "사용성", "wireframe review", "accessibility
audit", "handoff". You can also invoke it directly: `/ux-design-principles --review`.

## For agents that do NOT support skills

Just `Read` `skill/SKILL.md` into context and follow the modes above. No tooling,
API key, or build step is required — it is pure reference material.
