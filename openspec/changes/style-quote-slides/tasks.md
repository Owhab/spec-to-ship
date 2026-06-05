## 1. Implement Card Layout

- [x] 1.1 Replace all 12 quote slide HTML with the card layout: bordered container with accent left border, subtle background, decorative quotation mark, and centered quote text + description
- [x] 1.2 Use consistent UnoCSS classes: `border border-gray-700 rounded-lg border-l-4 border-l-blue-400 bg-white/5 max-w-2xl mx-auto`

## 2. Verification

- [x] 2.1 Run `pnpm run build` and verify all 12 quote slides render with the card layout on dark theme
- [x] 2.2 Visually confirm quote slides are distinct from surrounding content slides

## 3. Use Native Quote Layout

- [x] 3.1 Replace `layout: center` with `layout: quote` on all 12 chapter quote intro slides to use Slidev's native quotation display layout
