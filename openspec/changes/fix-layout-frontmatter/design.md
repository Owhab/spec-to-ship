## Context

Slidev v52 per-slide frontmatter requires a closing `---` separator (as documented in the Slidev frontmatter reference). Without it, the YAML-like key:value pairs are treated as Markdown content and rendered as visible `<p>` elements. 47 slides are affected — all layouts including `center`, `section`, and `quote`.

## Goals / Non-Goals

**Goals:**
- Add closing `---` to all 47 per-slide frontmatter blocks
- Ensure `layout:` directives are applied, not displayed as text

**Non-Goals:**
- Not changing slide content, transitions, or any other frontmatter keys
- Not modifying the global headmatter (which already has a closing `---`)

## Decisions

1. **Regex replacement** — Pattern: `\nlayout: (center|section|quote)\n\n(?!---)` → insert `---\n\n` between the layout line and the content heading. This is a mechanical fix — no content awareness needed.

## Risks / Trade-offs

- **Double separator risk** — Some slides might already have closing `---`. Mitigation: Regex uses negative lookahead to skip those.
