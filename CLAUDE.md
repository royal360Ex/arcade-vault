# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Project

Arcade Vault: a platform for playing games online and competing for the highest score. The repo is currently a fresh `create-next-app` scaffold (only `app/layout.tsx` and `app/page.tsx` exist). The README is written in Spanish.

Development follows **Spec Driven Design** using the `/spec` and `/spec-impl` skills from `Klerith/fernando-skills` (install with `npx skills@latest add Klerith/fernando-skills`). Follow that workflow: write or update a spec before implementing a feature.

## Commands

- `npm run dev`: dev server (Turbopack) at http://localhost:3000. Note that `next dev` rewrites the Next.js blocks in `AGENTS.md`.
- `npm run build` / `npm run start`: production build and serve
- `npm run lint`: ESLint (flat config, `eslint-config-next` core-web-vitals + typescript)

No test framework is configured yet.

## Stack and non-default configuration

- **Next.js 16.5 (App Router), React 19.3, TypeScript strict, Tailwind CSS 4.3.** Many APIs differ from older Next.js versions. Check `node_modules/next/dist/docs/` (`app/`, `architecture/`, `index.md`, `llms.txt`) before you write Next.js code.
- `next.config.ts` turns on `cacheComponents` and `partialPrefetching`, so caching and rendering follow the Cache Components model rather than the older defaults. Read the docs on caching and dynamic data before you add data fetching.
- Tailwind is wired through the `@tailwindcss/turbopack` loader on `*.css` in `next.config.ts`. There is no PostCSS config. Theme tokens live in `app/globals.css` via `@theme inline`.
- The root layout uses the globally generated `LayoutProps<"/">` type (also `PageProps`), and Next.js regenerates these types in `.next/types`.
- Path alias `@/*` maps to the repo root.
