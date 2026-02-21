# IdeaSwipe — Tinder for Ideas

## Overview
Mobile-first web app to swipe through ideas/projects. Right swipe = approve, Left swipe = pass. Works on phone browsers.

## MVP Features (by 8 PM)
1. **Card Stack** — Stack of idea cards with visual depth
2. **Swipe Gestures** — Touch swipe left/right with visual feedback (tilt, color overlay)
3. **Card Content** — Title, category badge, summary, earning potential, effort level, status
4. **Button Fallback** — ✗ and ✓ buttons for non-touch users
5. **Undo** — Undo last swipe
6. **Results Screen** — Summary of approved vs passed ideas at the end
7. **Category Filter** — Filter by category before starting
8. **Progress Bar** — Shows how many cards left
9. **PWA Ready** — Add to home screen, offline capable

## Tech Stack
- **Single HTML file** — No build step, instant deploy
- **Vanilla JS** — Touch events, CSS transitions, no framework
- **CSS Grid/Flexbox** — Mobile-first responsive
- **Data** — JSON embedded or fetched from API endpoint

## Data Source
- `~/clawd/ideas/ideas.db` — 64 ideas across 9 categories
- Export to JSON for the app
- Categories: consulting, content, oss-monetization, oss-opportunity, digital-products, saas, freelance-writing, freelance-consulting, infrastructure

## Swipe Actions
- **← Left** = Pass (red overlay, ✗ icon)
- **→ Right** = Approve (green overlay, ✓ icon)
- **↑ Up** = Super-like / Priority (blue overlay, ⭐ icon)

## Card Design
```
┌─────────────────────┐
│  [category badge]    │
│                      │
│  Title               │
│  ──────────          │
│  Summary text...     │
│                      │
│  💰 $200-500/mo      │
│  ⚡ medium effort     │
│  📊 proposed          │
└─────────────────────┘
```

## Color Scheme
- Background: #1a1a2e (dark)
- Cards: #16213e (navy)
- Approve: #00b894 (green)
- Pass: #e17055 (coral)
- Priority: #0984e3 (blue)
- Text: #dfe6e9 (light)

## Architecture
```
index.html          — Single file app (HTML + CSS + JS)
ideas.json          — Exported idea data
build-data.sh       — Script to export ideas.db → ideas.json
manifest.json       — PWA manifest
sw.js               — Service worker for offline
```

## Hosting
- Serve from DisClawd server (disclawd.net)
- Or simple `python -m http.server` for demo

## Timeline
- 4:30 PM — Spec done, data exported ✓
- 5:00 PM — Core swipe UI working
- 5:30 PM — Card design + animations
- 6:00 PM — Category filters + progress
- 6:30 PM — Results screen + undo
- 7:00 PM — PWA + polish
- 7:30 PM — Testing on phone
- 8:00 PM — Deploy + deliver MVP
