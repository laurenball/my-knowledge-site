# My Knowledge Site

## What this is
A personal knowledge site with deep, engaging topic pages.
Audience: everyone.
Tone: clear, informative, thoughtful, enlightening, interesting, creative.

## Tech stack
- Astro (static site generator)
- Tailwind CSS for styling
- Deployed on Netlify via GitHub

## Project structure
- src/pages/ — one .astro file per topic page plus index.astro
- src/layouts/ — shared page layout (TopicLayout.astro)
- src/components/ — reusable components including NewsSection.astro
- src/data/news-data/ — JSON files per topic (populated in Phase 2)
- src/data/topics.json — maps topic slugs to metadata and news keywords
- public/ — static assets

## Page conventions
Every topic page uses TopicLayout.astro as its wrapper.
Pages should include: a strong intro hook, key concepts with at least one visual or
interactive element, a key takeaways section, and a NewsSection component at the bottom
(renders nothing until news-data JSON exists for that topic).

## Adding a new topic page
1. Create src/pages/[slug].astro using TopicLayout
2. Add the topic to src/data/topics.json with slug, title, description, and newsKeywords
3. Add a link to it from src/pages/index.astro

## Design system
- Clean, minimal, lots of whitespace
- Font: system sans-serif stack
- Keep Tailwind classes consistent with existing pages
- No dark backgrounds on content areas — light and readable

## Deployment
Git push to main triggers auto-deploy on Netlify.
Always test with `npm run dev` before pushing.

## Phase 2 — news aggregator (not built yet)
A GitHub Actions cron job will populate src/data/news-data/[slug].json.
The NewsSection component reads this file — it already handles missing files gracefully.
Do not build the pipeline yet, just keep the slot ready.
