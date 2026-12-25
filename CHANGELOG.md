# Changelog

Notable changes to `@particle-academy/fancy-whats-new`, in
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format.

**BREAKING** marks anything that can stop working on upgrade. This package is
pre-1.0, so breaking changes land in MINOR releases — read those entries before
upgrading. Each one says what you must do.

---

## [Unreleased]

## [0.2.0] - 2026-12-25

**No code changed in this release.** It ships the `AGENTS.md` usage guide, documentation and maintenance. **What you have to do:** nothing.

### Changed

- Use Vitest, jsdom and a local React createRoot/act test harness; remove testing-library development dependencies without changing assertions or test counts.
- **CI: the lab-certificate gate verifies against the lab's rotated key list.**
  The lab's first signing key is retired: certificates it already issued still
  verify, and nothing new it signs ever can. Consumers do nothing.
- **Releases need a lab-run certificate.** `publish.yml` gains a read-only
  `lab-certificate` job that every publishing job needs: a tag is published only
  when the fancy-labs lab has certified that exact version and commit. Consumers
  do nothing; this changes how releases are cut, not what the package does.
- Rebranded the display name to Fancy Dev Kit (README and package description). Package names, the npm scope, URLs and the `fancy-ui` MCP id are unchanged.
- **Docs:** `AGENTS.md` is now the guide to using this package (install, its entries on the Fancy MCP catalog server, API essentials, traps), and it ships in the package. The contributor notes it held moved to `CONTRIBUTING.md`, and `CLAUDE.md` is now a symlink to it. The README points to the MCP server and to `AGENTS.md`. No code changed; nothing to do.
- CI: re-pin org third-party allowlist to 2614224

### Security

- Patch the cross-spawn development dependency tree for GHSA-ghv9-86vm-4v8m on Windows; the published package is unchanged.
- Patch the Vite development dependency tree for GHSA-p4f5-76q4-ffq7; dev-server only; the published package is unchanged.
- Patch the parse5 and semver development dependencies; the published package is unchanged.

## [0.1.1] - 2026-11-01

### Changed

- **The `@particle-academy/react-fancy` peer range now also accepts 6.x** (`>=5.41.0 <6.0.0` to `>=5.41.0 <7.0.0`). react-fancy 6.0.0 makes `Button` default to `type="button"` instead of submitting an enclosing form (Change Council CC-fancy-0003). Audited for that: its one `Button` (re-open the current cards) is an action and does not sit inside a form. No `Button` needed `type="submit"` and no `PromptInput` is used, so the package behaves the same on 5 and 6. On 6 its `Button`s also stop submitting a host form you happen to render it inside. Verified against react-fancy 6.0.0 locally (suite, typecheck and build all green, same test count as on 5). The devDependency stays on 5 for now: `@particle-academy/fancy-app-update` 0.7.0 (a dependency of this package) still caps react-fancy below 6, so a lockfile on 6 cannot resolve until it ships its own widened release. It moves to `^6.0.0` in a dev-only follow-up after that; nothing published changes. Widening only adds candidates, so the react-fancy you already have still resolves. **Consumer action:** none on react-fancy 5; on react-fancy 6 it works as-is.

- Test environment: jsdom moved to 30 (devDependency only), dropping the deprecated `whatwg-encoding`. Consumer action: none.

## [0.1.0] - 2026-10-21

The first release. **Show these once, stacked, then remember they were seen**:
for release notes after an app update, a welcome message, new posts, or anything
else that needs that UX.

### Added

- **`<WhatsNew load={(since) => WhatsNewGroup[]}>`**: on the first load after a
  refresh or login, the groups of cards newer than what this person last saw.
  `since` is the newest cursor they were shown (`null` on a first visit); groups
  come back newest first, as `{ id, label?, date?, cards }`, and a group with no
  cards is skipped. Cursors (a version, a post id, a timestamp) are compared for
  equality only and stored as strings.
- **Cards** in fancy-app-update's shape (`title`, `description?`, `image?`,
  `imageDark?`, `imageAlt?`, `id?`), plus one optional link,
  `action: { label, href }`, which closes the notice when followed.
- **`missed="all" | "latest"`**: stack every newer group (each card labelled with
  its group's `label` and `date` when present), or only the newest.
- **`firstVisit="latest" | "none" | "all"`**: what a first visit shows. `"none"`
  still records a baseline.
- **`storage={{ load, save }}`**, sync or async, defaulting to `localStorage`
  under `storageKey` (SSR-safe, touched only in effects). A store that fails to
  load shows nothing.
- **Seen on show**: the newest cursor shown is recorded once the notice is on
  screen in a visible tab. The README says why, and why "shown" rather than
  "returned".
- **`open` / `onOpenChange`**: a button shows the current cards on demand (the
  page-load notice if it is up, otherwise the newest group).
- **`labels`**, `position`, `style`, `className`, `cardClassName`, `depth`,
  `offset`, `color`, `scrollHint`, `renderCard` (told the card's group),
  `render`, `onSeen`, `onClose`.
- **Stable `data-fancy-whats-new-*` handles** on the notice (with its mode), every
  card (with its group's cursor) and every control.
- **`localStorageStore(key)`, `selectNew`, `withCards`, `cursorOf`** exported for
  custom surfaces.
- The cards are fancy-app-update's `FeatureCards` (`>=0.7.0 <2.0`), imported
  rather than copied.
