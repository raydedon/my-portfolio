# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev       # Dev server on http://localhost:3000
npm run build     # Production build
npm run start     # Serve the production build
npm run lint      # eslint . (flat config, eslint.config.mjs)
npx tsc --noEmit  # Type check
```

There is no test framework. `tsc` reads generated route types in `.next/`, so errors pointing into `.next/types` for routes that don't exist mean that output is stale; rebuild before investigating.

## Architecture

Personal portfolio: Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4.

**Routes** (`src/app/`):
- `/` stacks three sections: `Profile`, `Blogs`, `Contact`
- `/blogs` renders the same `Blogs` section on its own
- `/blogs/[slug]` is statically generated from `blogData.ts`
- `POST /api/contact` sends mail with nodemailer

**Blog content** is data, not Markdown or a CMS: posts are objects in [src/component/blogs/blogData.ts](src/component/blogs/blogData.ts) (`sections` of headings and plain-string paragraphs). Architecture diagrams are hand-written SVG components, selected by the post's `diagram` field. A new diagram needs the component, a new member in the `diagram` union, and a branch in `BlogArticle.tsx`. The heading in `Blogs.tsx` hardcodes the number of posts ("Two architecture stories").

**Contact flow**: `Contact.tsx` posts JSON to the API route and shows the returned `message` in a Sonner toast (`Toaster` is mounted in the root layout). The route needs the variables in `.env.example` (copy to `.env.local`) and returns 500 if any is missing. The recipient address is hardcoded in the route. User input placed in the HTML email must go through `escapeHtml`.

**Navigation**: `NavBar` is rendered by the root layout and is `fixed`, so pages need top padding and anchor targets need `scroll-mt-*` (the Contact link is `/#contact`).

## Styling and UI

- Use Tailwind utility classes. There is no `tailwind.config`; theme tokens live in `src/app/globals.css` (`@theme inline` and CSS variables).
- Two similarly named folders: `src/component/<feature>/` holds the app's own components, while `src/components/ui/` is where the shadcn CLI writes primitives (`components.json`: `base-nova` style, built on Base UI, lucide icons).
- `@/*` maps to `src/*`. Merge class names with `cn` from `@/lib/utils`.
- Add `'use client'` only to components that need state, effects or browser APIs; the blog components are server components.

## Code style

ESLint extends `eslint-config-next/core-web-vitals` and makes these errors: single quotes, spaces inside object braces, `no-unused-vars`, `no-undef`.
