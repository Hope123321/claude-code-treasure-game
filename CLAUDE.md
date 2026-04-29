# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install       # Install dependencies
npm run dev       # Start dev server at localhost:3000 (auto-opens browser)
npm run build     # Production build → /build directory
```

There are no test commands configured for this project.

## Architecture

Single-page React game (TypeScript + Vite). All game logic lives in [src/App.tsx](src/App.tsx) — there is no routing, no external state management, and no backend.

**Game loop:**
1. `initializeGame` randomly assigns treasure to one of 3 boxes and resets score to 0.
2. `openBox(id)` marks a box as open, adjusts score (+$100 for treasure, -$50 for skeleton), and sets `gameEnded` when treasure is found or all boxes are opened.
3. `resetGame` calls `initializeGame` again to restart.

All three state variables (`boxes`, `score`, `gameEnded`) are local `useState` hooks inside `App`.

**Styling:** Tailwind CSS utility classes with an amber color theme. Responsive grid switches from 1 column to 3 columns at `md` breakpoint. Custom CSS variables for light/dark theming are in [src/styles/globals.css](src/styles/globals.css).

**Animations:** Framer Motion (`motion` package) — chest rotation on open (`rotateY: 180`), hover/tap scale transforms, bounce/pulse for treasure and skeleton emoji states.

**UI components:** Pre-built shadcn/ui components live in [src/components/ui/](src/components/ui/). Only `Button` is used by the game currently; the rest ship with the template.

**Assets:**
- Images: [src/assets/](src/assets/) — closed chest, opened chest, skeleton chest, key cursor icon
- Audio: [src/audios/](src/audios/) — `chest_open.mp3` (treasure), `chest_open_with_evil_laugh.mp3` (skeleton)

**Path alias:** `@` resolves to `/src` (configured in [vite.config.ts](vite.config.ts)).

## Planned Enhancements (from README)

The README describes several unimplemented features intended as exercises:
- Wire up the audio files on chest open events
- Change the hover cursor to [src/assets/key.png](src/assets/key.png)
- Add a win/tie/loss screenshot-based UI
- SQLite-backed sign-up/sign-in flow
- Deploy to Vercel or GitHub Pages
