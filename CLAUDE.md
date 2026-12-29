# CLAUDE.md

> Stacks on the workspace root `CLAUDE.md`, which loads by itself. Only what the code does not show.

sagas is Sagar's library of unfinished books (original fantasy, fan fiction, essays), written in the open one chapter at a time. A static site with no backend, live at https://sagargupta.online/sagas. The repo is public.

## Run and check

```
pnpm install
pnpm dev             # http://localhost:4321/sagas/
pnpm dev:demo        # same, with the demo book from tests/fixtures/books/
```

Before a PR:

```
pnpm format:check
pnpm verify:content  # cross-file rules the schema cannot see
pnpm check
pnpm build
```

After a change to a page or a reader script, also run `pnpm build:demo` and then `pnpm test:e2e:demo`. CI runs all of this, plus `pnpm test:e2e` on the real build and a check that the demo book is not in it. Without `SAGAS_FIXTURES` the reader tests use the first real chapter and skip while the shelves are empty.

`pnpm screenshots` rewrites the README images from a running `pnpm preview` of a demo build; CI does not run it.

## Not visible in the code

- A push to `main` deploys to GitHub Pages (`.github/workflows/deploy.yml`). No variables or secrets to set.
- Every chapter on `main` is on the live site, whatever its `status`. `publishedOn` only adds it to the RSS feed.
- `_outline.md` and `_bible.md` sit in the book's folder, outside the content globs. They are public with the repo, so no spoilers in them. A `_` file inside `chapters/` is still loaded as a chapter.
- `src/content/books/README.md` is the authoring contract.
- The demo book in `tests/fixtures/books/reader-demo/` loads only when `SAGAS_FIXTURES` is set. Never move it under `src/content/`: deploy builds stay free of fixtures. Set the flag through `scripts/with-fixtures.mjs` (the `:demo` scripts), because an inline `VAR=1 cmd` fails in the Windows shell pnpm uses. Keep chapter 1 long enough to scroll on every viewport, or the progress tests prove nothing.

## Gotchas

- `--` in Markdown must reach the page as `--`: keep `smartPunctuation: false` in `astro.config.mjs`.
- The site lives under `/sagas`, so every internal link goes through `withBase()` from `src/lib/shelf.ts`, never a raw `/path`. That includes the `@astrojs/rss` link fields, which get neither `site` nor `base` applied.
- Page links use `bookHref()` and `chapterHref()`, which end in `/`; files (`/rss.xml`, `/favicon.svg`) use `withBase()` without one. `astro preview` returns 404 for a page URL without the slash, so tests use the slash form.
- Write `-webkit-backdrop-filter` before `backdrop-filter`. The CSS minifier keeps only the last of the pair and Chromium ignores the prefixed one, so the other order ships no blur.
- When an agent runs them, Astro starts `astro preview` and `astro dev` as background servers and the command returns. Playwright then reports "Process from config.webServer exited early": run `pnpm test:e2e` again (it reuses the running server), and finish with `pnpm exec astro preview stop`.
- pnpm needs `allowBuilds` in `pnpm-workspace.yaml` for esbuild and sharp, or installs fail.
- Fontsource imports name `index.css`, or `astro check` fails. Fonts are self-hosted; no Google Fonts CDN.

## Rules here

- Prose (everything under `src/content/`) is CC BY-NC-ND 4.0 and code is MIT. Neither gets relicensed.
- Chapter Markdown is Sagar's writing voice, not code: never "fix" his style, and fix typos only when asked.
- Fan fiction is free and non-commercial, always.
- Reading is the product: check any UI change on a phone viewport first. Read `.impeccable.md` before design work.
- `src/styles/global.css` ends with a `prefers-reduced-motion` block that stills every CSS animation and transition. It is this site's choice and stays, an exception to the global rule against adding one. New CSS motion is already covered by it.
