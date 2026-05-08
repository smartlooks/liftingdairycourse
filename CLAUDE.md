# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Tech Stack

- **Framework**: Next.js 16 (App Router)
- **Language**: TypeScript 5
- **Styling**: Tailwind CSS v4 (configured via `@tailwindcss/postcss`)
- **Runtime**: React 19 with React Compiler (babel-plugin-react-compiler)

## Commands

```bash
npm run dev      # Start development server at localhost:3000
npm run build    # Production build
npm run start    # Start production server
npm run lint     # Run ESLint
```

## Architecture

This is a standard Next.js App Router project. All routes are in `src/app/` using the file-system based router. The entry point is `src/app/page.tsx` with a root layout in `src/app/layout.tsx`.

Global styles are in `src/app/globals.css` - Tailwind v4 uses `@import "tailwindcss"` syntax. CSS variables and theme customization via `@theme inline` blocks.

## Key Config Files

- `next.config.ts` - Next.js configuration
- `tailwind.config` - Not present; Tailwind v4 uses CSS-first configuration in globals.css
- `eslint.config.mjs` - ESLint 9 flat config
- `tsconfig.json` - TypeScript configuration