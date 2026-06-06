## Why

The workshop currently lacks clear branding — no speaker attribution, no persistent speaker/organizer footer, and the title "Spec to Ship" underplays the creative "idea" phase. A branded first slide with speaker details, a consistent footer on every slide, and the title "Idea to Shop" better communicate the full creative-to-production journey.

## What Changes

- **First slide redesign**: Creative, branded opening with Speaker: Abdul Owhab and Organized By: Coder71 Limited
- **Title change**: "Spec to Ship" → "Idea to Shop" across global config, first slide, all text references, and closing slide
- **Global footer**: Add a persistent footer/bottom bar on every slide showing speaker name and organizer
- **Q&A slide update**: Remove duplicated speaker info (now in global footer); update closing text

## Capabilities

### New Capabilities
- `workshop-branding`: First slide branding with speaker attribution, organizer credit, and creative title presentation
- `global-slide-footer`: Persistent footer component displayed on all slides with speaker name and organizer

### Modified Capabilities
<!-- No existing specs are being modified — these are new presentation features -->

## Impact

- `slides.md`: Frontmatter title changed, first slide redesigned, all "Spec to Ship" text replaced with "Idea to Shop", Q&A slide updated
- `components/GlobalBottom.vue`: New Vue component for persistent footer (if using Slidev global components)
- `style.css` or inline `<style>` block: Footer styling
