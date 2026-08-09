# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project state

`jbphonefix` is a Vite + React 19 + TypeScript single-page app for **JB Phone Fix** (a phone repair business; the design work in `.input/` is titled in French).

**`src/` is still the unmodified Vite starter template** — `App.tsx` is the Vite/React counter demo and `README.md` is the stock Vite template readme. Neither describes the actual product. The first real feature work replaces them wholesale; don't try to preserve the demo markup, and don't treat the root `README.md` as project documentation.

## Commands

```bash
npm run dev       # Vite dev server with HMR
npm run build     # tsc -b (project references) then vite build
npm run lint      # eslint .
npm run preview   # serve the production build from dist/
```

There is no test framework installed. If tests are needed, ask before adding one — nothing in the project implies a choice yet.

`npm run build` type-checks first via `tsc -b`, so a type error fails the build even when Vite itself would happily bundle (Vite strips types without checking). Run `npm run build` — not just `dev` — to validate types.

## TypeScript configuration

Three-file project-references setup: root `tsconfig.json` has no files and only references `tsconfig.app.json` (covers `src/`, DOM libs, `react-jsx`) and `tsconfig.node.json` (covers `vite.config.ts` only, node types). Adding a build-time config file at the root means adding it to `tsconfig.node.json`'s `include`, not the app config.

Flags that commonly bite:
- `noUnusedLocals` / `noUnusedParameters` — an unused import or param breaks the build, not just lint.
- `verbatimModuleSyntax` — type-only imports must be written `import type { Foo } from …`.
- `erasableSyntaxOnly` — no enums, no `namespace`, no parameter properties in constructors.
- `allowImportingTsExtensions` — the scaffold imports `./App.tsx` with the extension; match that style.

## Conventions established by the scaffold

- Entry point `src/main.tsx` mounts `<App />` into `#root` inside `<StrictMode>` (effects run twice in dev).
- Global CSS tokens live in `src/index.css` as `:root` custom properties with a `@media (prefers-color-scheme: dark)` override block. These are still the Vite template's purple/neutral palette — replace the token *values* when the JB Phone Fix brand is applied rather than introducing a parallel color system. Component styles go in a sibling CSS file imported by the component (`App.css` ← `App.tsx`).
- SVG icons come from a sprite at `public/icons.svg`, referenced as `<use href="/icons.svg#icon-id">` (root-absolute path — `public/` is served at `/`). Add new icons as `<symbol>` entries there rather than as separate files.
- Images imported from `src/assets/` are bundled and hashed; files in `public/` are copied verbatim.

## The `.input/` design handoff

`.input/wireframes-pour-formulaire/` is an exported bundle from Claude Design (claude.ai/design) — HTML/CSS/JS prototypes intended to be reimplemented in React, matching visual output rather than the prototype's internal structure.

**Where the design actually lives:** the bundle's HTML entry point, `project/JB Phone Fix Wireframes.dc.html`, has an **empty `<x-dc>` body** — no markup was exported, and `project/support.js` is just the generated `dc-runtime` renderer, not design work. The real design is the **image mockup** at `project/uploads/0865D3F3-092F-4FA9-A300-60F01BC4388D.png`: a full French-language landing page (nav Accueil/Services/À propos/Avis/Nous trouver/Contact, hero "Votre téléphone entre de bonnes mains", testimonials carousel, 3-step process, popular-repairs grid, location/map block, closing CTA banner). Read that image to get the layout; there is no CSS source to copy dimensions from, so expect to derive spacing by eye.

Brand assets: `project/brand/jb-logo.png` and `.input/IMG_7984.png` (same logo). Brand palette from the mockup — blue `#1E6FFF`-ish primary, lime-green accent, navy `#0F2544`-ish text; tagline "RAPIDE. FIABLE. RÉPARÉ." Business is in Brossard / Rive-Sud de Montréal, so **UI copy is French**.

The project is named "Wireframes pour formulaire" (form wireframes), but no form design was exported — if a task involves the diagnostic/contact form, ask the user for that design before building it.

`.input/` is **gitignored on purpose** — it is local-only source material, not part of the repo and not published. Don't un-ignore it. Don't import from it into `src/` either: copy any asset you need (e.g. the logo) into `src/assets/` or `public/` explicitly, so the build never depends on an untracked directory.

## Git

Default branch `main`, remote `origin` → `https://github.com/bastienfrank26/jbphonefix.git` (also recorded in `.input/github`). **The GitHub repo is public** — treat anything committed as published, including everything under `.input/`.
