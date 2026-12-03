# AGENTS.md

This is an Astro 5 static site — an academic personal homepage (single page). Editorial minimalist design: warm paper background, serif typography, monospace metadata.

## Commands
- `npm run dev` — start dev server at localhost:4321
- `npm run build` — production build to dist/
- `npm run check` — type-check Astro templates and TypeScript
- `npm install` — install dependencies

## Architecture
- **Astro 5** with static output, deployed to GitHub Pages
- **Single page** `src/pages/index.astro` — the entire site; header nav is anchor links (`/#news`, ...)
- **Single config file** `src/config.ts` — all site settings (identity, hero copy, section toggles)
- **CSS design system** in `src/styles/global.css` — CSS custom properties
- No content collections, no blog, no RSS (removed; do not reintroduce without asking)

## Key conventions
- **Fonts**: Newsreader (serif, content) + JetBrains Mono (monospace, metadata) + Inter (sans-serif, small UI text) via Bunny CDN
- **Space scale**: 4px base, powers of 2 (--space-xs through --space-2xl)
- **Type scale**: --text-xs (12px) through --text-5xl (72px)
- **Colors**: warm ivory bg (#f4f3ec), text (#1c1b19), secondary (#55524c), muted (#a09a90), clay accent (#c15f3c), border (#e4e1d6)
- **Layout**: max-width 820px (content, centered as one column), 680px (body text). About Me paragraphs span the full content column so their left and right edges align with the portrait and section dividers.
- **Responsive**: no layout breakpoint. Type, portrait, gaps, and nav scale with `clamp()`. A `.row` stays label + body until the line runs out of room, then the body wraps under the label.
- **Weight tiers**: strict 2-tier system via `--weight-regular` (400) and `--weight-bold` (600) — bold only for page/section headings, multi-line entry titles (`.row-title`, `.paper-title`), and inline `<strong>`; regular for everything else (nav, hero subtitle/links, prose, descriptions, single-line `.row-text`, and all mono metadata)

## Content & authoring
- **Full guide: `docs/CONTENT.md`** — how to update data files. Read it before editing content.
- All content lives in `src/data/*.json` + `src/data/intro.md` (single source of truth, also read by the GitHub profile updater in `github_myprofile_updater/`).

## Homepage editing
- Edit `src/pages/index.astro` directly
- Sections use `<Section title="..." id="...">` wrapper (id = anchor target); the intro block is a plain `<section>` without heading
- Hero (name, tagline, text links, pencil-sketch top) is `src/components/Hero.astro`, driven by `homePage` in `src/config.ts`; the top is `src/components/HeroTop.astro` + `src/scripts/heroTop.ts` (raw WebGL2, decorative, no dependencies, static under `prefers-reduced-motion`)
- Unified row — one entry format for all sections: `<div class="row"><span class="row-label">DATE / VENUE / ROLE</span><div class="row-body"><div class="row-title">TITLE</div><div class="row-sub">SUBLINE</div></div></div>`
- `row-sub`/`row-desc` are optional sub-lines; `.rows-compact` wraps single-line sections (Honors, Services) for tighter rhythm
- Citations: `<CitationCount paperId="mrf-JvkAAAAJ:XXXXX" />` (fetches from Google Scholar CDN; renders nothing when count is 0; `paperId` is optional per-paper in `publications.json`)

## Git workflow

1. Start each feature, fix, maintenance task, or content change from an up-to-date `main`. Run `git switch main` and `git pull --ff-only`, then create a fresh branch with `git switch -c <branch>` before editing. Use `feat/<slug>`, `fix/<slug>`, `chore/<slug>`, or `content/<slug>` and keep one task per branch.
2. Run `npm run check` and `npm run build` locally. Once both pass, push the task branch and open a pull request against `main`. Keep `main` protected from direct pushes, force pushes, and deletion.
3. Wait for the PR's `CI` workflow (`npm ci && npm run check && npm run build`) to pass, then use **Squash and merge**. The merge triggers the GitHub Pages deployment.
4. Once the PR is merged, switch back to `main` and run `git pull --ff-only`. Delete the remote task branch with `git push origin --delete <branch>` if GitHub has not already removed it, then run `git fetch --prune`. Delete the local task branch with `git branch -d <branch>`. If Git refuses after a squash merge, verify that the merged PR's head SHA matches the local branch tip before using `git branch -D <branch>`.

The bot maintains `google-scholar-stats` separately. Exclude it from task-branch cleanup.

## Design rules (never break these)
1. No background colors on content items (except badges)
2. No border-radius or box-shadow on cards (there are no cards)
3. Serif for content, monospace for metadata (dates, badges, sub-headings, nav, tags), sans-serif only for small UI text
4. Hover effects are color transitions plus at most a slight scale — no shadow, no background change. Scale must use the two `--hover-scale-*` tokens (text 1.02 / icon 1.1), never a raw value
5. Left-aligned — never center text
6. Section dividers are top-borders on headings, not between items
