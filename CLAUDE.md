# haunted.fail/blogue

Astro 6 blog. TypeScript + Svelte 5 + Tailwind v4. Japanese-first, English secondary.

## Commands

```bash
pnpm dev          # dev server → http://localhost:4321
pnpm build        # Astro build + Pagefind index
pnpm preview      # preview dist/
pnpm check        # Astro project checks
pnpm type-check   # tsc --noEmit --isolatedDeclarations
pnpm lint         # Oxlint
pnpm lint:fix     # Oxlint --fix
pnpm fmt          # Oxfmt (tabs, double quotes)
pnpm fmt:check    # dry-run format check
pnpm test         # Playwright (spins up dev server automatically)
pnpm test:update  # update visual snapshots after intentional UI changes
pnpm new-post     # scaffold new post in src/content/posts/
```

Always use `pnpm`. `npm`/`yarn`/`bun` blocked via preinstall hook.

## Layout

```
src/
  pages/          # Astro routes (.astro)
  layouts/        # Page layouts
  components/     # UI — PascalCase .astro / .svelte
    comment/
    control/
    misc/
    widget/
  content/
    posts/<slug>/ # Blog posts (ja default, en/ subdir for translations)
    spec/         # Static pages (about, friends, etc.)
  plugins/        # Remark/Rehype/ExpressiveCode plugins
  styles/         # Global CSS / Stylus
  i18n/           # Translation strings
  utils/          # Shared utilities
public/           # Static assets (served as-is)
src/assets/       # Processed assets (sharp, OG images)
tests/            # Playwright specs + snapshots
scripts/          # One-off Node scripts (update-zenn, fetch-sponsors)
```

## Coding conventions

- **Tabs** for indentation (enforced by Oxfmt).
- **Double quotes** for JS/TS strings.
- Component filenames: `PascalCase.astro` or `PascalCase.svelte`.
- Content slugs: kebab-case directory names under `src/content/posts/`.
- `tsc --isolatedDeclarations` — explicit return types on exported functions.
- Svelte 5 runes syntax (`$state`, `$derived`, `$effect`) — not legacy Options API.

## After editing code

```bash
pnpm fmt          # always format
pnpm lint:fix     # fix lint issues
pnpm type-check   # verify types
```

For UI changes: run `pnpm dev`, verify in browser at `http://localhost:4321`, then `pnpm test`.
If visual snapshots need updating: `pnpm test:update`.

## Commit style

Short, imperative, lowercase. No dot at end.

```
fix format
add liquid glass ui
update og image layout
```

No `Co-Authored-By` lines.

## i18n

Default locale: `ja` (no prefix). English: `/en/` prefix.
Translation strings in `src/i18n/languages/`. Match both locales when adding copy.

## Content frontmatter

Follow existing posts in `src/content/posts/` for frontmatter schema.
Use `pnpm new-post` to scaffold — don't hand-write the directory structure.

## Testing

Playwright visual snapshots in `tests/*.spec.ts-snapshots/`. Snapshots are OS-specific (darwin).
`pnpm test` auto-starts dev server. No manual server start needed.
After intentional UI changes run `pnpm test:update` and commit updated snapshots.

## OG images

Generated at build time from `src/pages/og/`. Use `@napi-rs/canvas` + `sharp`.
Test with `pnpm preview` or the `__ogtest` route in dev.
