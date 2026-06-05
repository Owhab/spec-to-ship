## 1. Add Closing Frontmatter Separators

- [x] 1.1 Insert closing `---` after every per-slide `layout:` directive (47 slides): pattern `layout: X\n\n` → `layout: X\n\n---\n\n` where not already closed

## 2. Verification

- [x] 2.1 Run `pnpm run build` and confirm no `layout:` text appears in rendered JS output
- [x] 2.2 Verify layouts render correctly (section dividers use section layout, quotes use quote layout, content uses center)
