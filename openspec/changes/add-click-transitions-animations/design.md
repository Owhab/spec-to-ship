## Context

The workshop slide deck (`slides.md`) is a single-file Slidev presentation with ~15 chapters. Currently, every slide renders all content simultaneously — there is no progressive reveal. Slidev v52 natively supports click-based interactions through the `<v-clicks>` wrapper and `v-click` directive. These are controlled by a `clicks: true` (or `clicks: n`) frontmatter option. The deck already uses `transition: slide-left` for slide-to-slide transitions.

## Goals / Non-Goals

**Goals:**
- Enable `clicks: true` in the global YAML frontmatter
- Apply `<v-clicks>` wrappers to all unordered lists, ordered lists, and tables across the deck
- Add `v-click` directives to grid card items, quote blocks, and diagram preambles
- Ensure section dividers (`layout: section`) render all at once (no clicks)
- Preserve the existing `slide-left` transition behavior

**Non-Goals:**
- No custom Vue components or animation libraries (use Slidev built-ins only)
- No slide-specific transition overrides (e.g., per-slide `transition:` frontmatter)
- No `<v-click.hide>` or click-hiding patterns (too confusing for presenter; keep it additive-only)
- No presenter-note or speaker-note integration changes
- No export/PDF behavior changes

## Decisions

**Decision 1: Use Slidev's native `<v-clicks>` and `v-click`**

- **Rationale**: These are the standard, zero-dependency way to add click interactions in Slidev. No additional npm packages needed. Works in presenter mode, overview mode, and PDF export. No custom code to maintain.
- **Alternatives considered**: (a) Custom Vue `<Transition>` components — more powerful but adds complexity and maintenance burden. (b) CSS animation-based reveals — harder to control via presenter clicks. (c) `v-click.hide` — adds complexity for the presenter; rejected as confusing for a live workshop.
- **Trade-off**: `<v-clicks>` adds wrapper `<div>` elements which could theoretically affect grid layouts. In practice, Slidev's default styling preserves grid behavior through CSS `display: contents` internally. We'll verify on all grid slides.

**Decision 2: Apply clicks globally via frontmatter `clicks: true`**

- **Rationale**: Enabling once in global config is simpler than per-slide `clicks: true` frontmatter. All slides get click support with zero per-slide config changes.
- **Alternative considered**: Per-slide opt-in via per-slide `clicks: true` frontmatter — gives finer control but doubles markup effort and is error-prone (forgetting it on one slide means no clicks there).
- **Trade-off**: Global enable means slides NOT using v-clicks/v-click still process click events (they just advance immediately). This is the expected default behavior in Slidev.

**Decision 3: Apply v-clicks at the direct wrapper level, not the top-level slide**

- **Rationale**: Each content block (list, table, grid) gets its own `<v-clicks>` wrapper. This prevents coupling between different content sections on the same slide and allows finer control.
- **Alternative considered**: One `<v-clicks>` around the entire slide content — too coarse; means ALL items must be clicked through before seeing the next slide, which could require many clicks on dense slides.
- **Trade-off**: More `<v-clicks>` blocks per slide means more wrapper elements, but since each block advances independently, the presenter can click through related items together.

**Decision 4: Section dividers get no click interactions**

- **Rationale**: Section dividers are chapter transitions. Adding clicks would require the presenter to click to see "Chapter 1" then click again for the subtitle — breaking pacing and adding friction. These slides should appear instantly.
- **Verification**: We won't wrap section content in `<v-clicks>`. The `layout: section` directive already implies full-reveal behavior.

## Risks / Trade-offs

- **Risk**: Grid layouts may break when individual cards are wrapped in `v-click` (the `v-click` wrapper adds a `<div>`). → **Mitigation**: Use `v-click` as a directive on the card divs themselves rather than wrapping. Test all grid slides after changes.
- **Risk**: Long lists (10+ items) in `<v-clicks>` require many clicks to fully reveal. → **Mitigation**: Group related items inside `<v-clicks>` with `:at="index"` grouping where clusters make sense (e.g., 3 items per click). Evaluate per-list during implementation.
- **Risk**: Presenter accidentally advances past a `layout: section` divider too quickly. → **Mitigation**: Section slides already appear all at once; this is existing behavior, not introduced by this change.
- **Risk**: Mermaid diagrams inside `<v-clicks>` may fail to render correctly (Mermaid runs on mount and may not re-render when revealed). → **Mitigation**: Place Mermaid blocks outside `<v-clicks>` wrappers and use a preceding `v-click` on the preamble text only.
