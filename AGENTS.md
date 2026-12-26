<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

# gonoplan-web — agent guide

Next.js 16 static export · React 19 · Tailwind v4 · TanStack Query · Zustand ·
MapLibre · Capacitor iOS. This section sits outside the block above because
`next dev` rewrites that block. It holds what you must know first and says which
document to open for the rest; do not copy those documents here.

## This is a phone app

The same `out/` folder is served on the web and bundled into an iOS app. Judge
every screen at 375 × 812 and by phone norms: 44 pt touch targets, 11 px minimum
text, safe areas. Disabled pinch-zoom is deliberate, not a bug to report.

## Rules that are easy to break

1. **There is no server at runtime** (`output: 'export'`). No server actions,
   route handlers or request-time rendering.
2. **Link to records through `src/lib/navigation/links.ts`**, by query string.
   Never hand-write `/place?p=…`.
3. **Wrap any reader of `useSearchParams()` in `<Suspense>`**, or the export fails.
4. **TanStack Query is the only cache of server data.** Never copy it into Zustand.
5. **Tokens never go in `localStorage`.**
6. **Every user-facing string is a key in both `en.ts` and `vi.ts`**
   (`src/i18n/messages/`). Vietnamese is the default language.
7. **Show errors through `useErrorMessage()`**, never the server's `message`.
8. **`src/types/api.d.ts` and `contracts/openapi.json` are generated.** To change
   them, change the API's Zod schema and run the contract steps below.
9. **`src/components/ui` imports nothing from `src/features`.** Nothing enforces
   this; `Chip.tsx` already breaks it, so do not take that as the pattern.
10. **Colours, sizes and shadows are tokens** in `src/app/globals.css`, not literals.
11. **Nothing secret in `NEXT_PUBLIC_*`**: it ships to every visitor.

## Read before you change

| Changing | Read |
|---|---|
| Any code | `../gonoplan-agora/docs/07-conventions.md` §1 and §3 |
| Where something belongs | `../gonoplan-agora/docs/10-frontend.md` §9, then §2 |
| Data, session, location | `../gonoplan-agora/docs/10-frontend.md` §3 |
| Offline or install | `../gonoplan-agora/docs/10-frontend.md` §5 |
| UI | `../gonoplan-agora/docs/10-frontend.md` §7 |
| iOS shell | `../gonoplan-agora/docs/10-frontend.md` §8 |

Specs live in the `gonoplan-agora` repository, checked out beside this one. Edit
them there, not in `docs/` here.

## When the API contract changes

`npm run openapi:generate` in `../gonoplan-api`, then `npm run contract:sync` and
`npm run codegen` here.

## Done means

- `npm run typecheck`, `npm run lint` and `npm test` pass. CI here does not run
  the tests, so a failure you skip reaches `main` unseen.
- `npm run build` passes if you touched routes, `useSearchParams()` or config.
- A visible change was looked at in a browser at 375 × 812, against an API on the
  local database (see `../gonoplan-api/AGENTS.md`), including its empty, loading
  and error states.
- The report says what was **not** verified.
