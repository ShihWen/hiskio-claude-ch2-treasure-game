# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install
npm run dev      # Vite dev server on port 3000, opens the browser
npm run build    # Production build to build/ (not Vite's default dist/)
```

No tests, linter, or type checker are configured. There is no `tsconfig.json` and `typescript` is not a dependency, so `npm run build` strips types without checking them.

## Architecture

A client-only React 18 + Vite single-page game exported from Figma Make. There is no backend, routing, or persistence.

All game logic and UI live in `src/App.tsx`. Three chests are created and one randomly holds the treasure. Opening the treasure scores +166 and a skeleton scores -50. The game ends when the treasure is found or every chest is open. Animations use `motion/react`; images and audio are imported as ES modules from `src/assets` and `src/audios`.

`src/components/ui/` is the stock shadcn/ui set. `App.tsx` uses only `button`; the rest is available but unused.

## Gotchas

- **Tailwind is not installed.** `src/index.css` is precompiled Tailwind v4 output containing only the classes that were in use at export time. A new utility class has no effect unless it is already in that file (e.g. `bg-amber-600` exists, but `bg-amber-300` and `mt-6` do not). Search `src/index.css` before using a class; otherwise use inline styles, add the CSS by hand, or set up Tailwind properly.
- **`src/styles/globals.css` is not loaded.** `src/main.tsx` imports only `src/index.css`, so edits to theme variables in `globals.css` do nothing.
- **Versioned imports.** Files in `src/components/ui/` import packages with a version suffix (e.g. `lucide-react@0.487.0`), which `resolve.alias` in `vite.config.ts` maps to the real package. A new versioned import needs a matching alias; ordinary code should import the plain package name.
- **`chestOpenSound` and `evilLaughSound` are imported in `App.tsx` but never played.** `src/assets/key.png` is also unused. The README is a tutorial script whose exercises wire these up (chest sounds, key hover cursor), so they are not dead code to clean up.
