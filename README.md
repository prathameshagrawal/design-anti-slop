# design-anti-slop

A Claude skill that stops AI-generated design from looking like AI-generated design.

## Install

```bash
npx skills add https://github.com/prathameshagrawal/design-anti-slop --skill design-anti-slop
```

Works with Claude Code, Cursor, Gemini CLI, Codex, and 10+ other agents.

## What it does

Detects and fixes the converging patterns that make AI-generated landing pages and dashboards look identical — not just the surface tells (purple gradients, rounded cards) but the structural and conceptual ones that no amount of color-swapping can fix.

**Two modes:**

- **Mode A — Pre-generation:** When you ask Claude to build a landing page or dashboard, the skill intercepts and asks four targeted questions before writing any code, so Claude has something specific to sample from instead of the distribution mean.
- **Mode B — Post-generation:** When you share an existing design for review, the skill runs a three-layer audit (visual → structural → conceptual) and ranks fixes by actual impact, not ease.

## Pattern catalog

25 named patterns across three layers:

- **Visual (V1–V9):** purple/indigo gradients, no typographic hierarchy, gradient headline fills, uniform rounded-2xl, unrestyled icon stamps, ubiquitous drop shadows, decorative blobs, glassmorphic cards, 3D clay illustrations
- **Structural (S1–S9):** canonical SaaS hero, three-box feature grid, logo soup, fake testimonial carousel, bento grid, uniform-everything pages, generic dashboard sidebar, four-KPI-card row, decorative charts
- **Conceptual (C1–C7):** aspirational-empty headlines, verb slop, generic sections, abstract demo visuals, no point of view, fake specificity, missing functional states

## Why it's built this way

AI design slop is a statistical problem, not an aesthetic one. Models sample near the center of their training distribution when constraints are absent. Banning specific tokens (no purple, no Inter) just shifts the peak — the distribution stays centered. The only durable fix is forcing specificity upstream. That's what this skill does.

## License

MIT
