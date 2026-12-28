# Changelog

## 1.2.3

### Fixed

- The installed blog routes failed TypeScript checks with three errors, which
  broke projects that run `tsc` in their build. `fetchBlogData` in `-data.ts`
  now sets `strict: { output: false }`, because TanStack's type check for
  serializable results rejects the type of the post's JSON-LD schema. Nothing
  changes at runtime.

If you already installed the routes, change `createServerFn({ method: 'GET' })`
to `createServerFn({ method: 'GET', strict: { output: false } })` in
`src/routes/blog/-data.ts`, or re-run `npx dropinblog-tanstack install`.
Re-running overwrites `src/routes/blog`.

## 1.2.2

### Fixed

- Search did not open when a visitor landed on a post and then clicked through to
  the blog. The search script now loads on the first page that has the search box.

### Changed

- Requires `@dropinblog/react-core` 1.2.2, which loads blog search and keeps the
  menu and search working after a visitor leaves the blog and comes back.

Updating both packages is enough. You don't need to run the installer again.

## 1.2.1

### Fixed

- The README's `__root.tsx` example rendered `<Outlet />` without importing it.

### Changed

- Builds and tests now run against `@dropinblog/react-core` 1.2.1, the latest.
  The peer range stays `^1.2.0`, so existing installs need no change.

## 1.2.0

### Added

- Draft and scheduled post previews. The admin's "Preview Post" link adds
  `?preview=<token>`; the `/blog/$` route now reads it and passes it through
  `fetchBlogData` to `resolveBlogData(splat, config, { preview })`, which
  fetches the post uncached. Requires `@dropinblog/react-core` 1.2.0.

To get it, re-run `npx dropinblog-tanstack install` (it overwrites
`src/routes/blog`), or update `$.tsx`, `index.tsx` and `-data.ts` there to
match the new templates: `fetchBlogData` now takes `{ splat, preview }`.

## 1.1.1

### Fixed

- Blog routes returned 500 on `@tanstack/react-start` 1.169+ with
  `inputValidator is not a function`. 1.169.0 replaced
  `createServerFn().inputValidator()` with `.validator()`.
- The installed `-data.ts` now calls `.validator(...)`. On `@tanstack/react-start`
  below 1.169.0, the installer rewrites it to `.inputValidator(...)`, and it
  prints which one it used. When it can't find `@tanstack/react-start` in
  `node_modules`, it uses `.validator(...)` and prints a note.

If you installed the routes with 1.1.0 on 1.169+, change `.inputValidator` to
`.validator` in `src/routes/blog/-data.ts`, or re-run
`npx dropinblog-tanstack install`. Re-running overwrites `src/routes/blog`.
