# Review checklist

## Manifest

- [ ] Matches the manifest rules in the API skill's `references/manifest.md`; no unknown keys.
- [ ] `id` reverse-DNS, lowercase, 3+ parts, stable (changing it loses the user's settings and storage).
- [ ] `version` SemVer and bumped for a release; `adanotchVersion` set to the oldest app actually supported.
- [ ] `main` points at the built `.js` bundle, and it exists after the build script runs.
- [ ] `slots` lists only what the code renders (`compact` only if it sets `view.compact`).
- [ ] `refresh`: network extensions use `"manual"` or ≥ a few minutes; nothing faster than the data changes.
- [ ] Every setting except `secret` ones has a `default`; `select`/`multiselect` have `options`; the `default` is one of them.
- [ ] Private values (access keys for web services) are settings of type `"secret"`, read with
      `AdanotchKit.secrets.get`, never hard-coded,
      never in `storage` or `console`.
- [ ] Deprecated `triggers` / `priority` removed.
- [ ] `description` says plainly what the extension does and, if it sends data anywhere, what and where.

## Permissions (least privilege)

- [ ] Each permission is used by the code (Adanotch's `lint` warns on unused ones: users see every permission asked).
- [ ] Every API and event used has its permission (lint warns; at runtime it's a `PermissionError`).
- [ ] `network:` hosts are as narrow as possible (`api.example.com`, not `example.com`, unless subdomains are needed);
      every fetched host and every `ui.image` host is declared.
- [ ] `clipboard.read` and `network:*` are high risk: justify them; never send clipboard content to the network
      unless that is the extension's stated purpose.
- [ ] `files.drop` is not requested (no kit API uses it yet).
- [ ] The extension still renders something sensible when a permission is denied or revoked.

## Lifecycle and runtime limits

- [ ] `AdanotchKit.activity` called once, at top level.
- [ ] No synchronous turn near 200 ms: no big loops, no huge `JSON.parse` of a 5 MB body in one go when a smaller
      endpoint exists, no busy-waiting.
- [ ] No `setInterval` that re-renders every second to show time: use `ui.timer` / `ui.countdown`.
- [ ] Timers and event handlers are created in `setup`, not in `update` (which runs repeatedly and would leak them).
- [ ] `update()` never throws for expected failures; network calls catch `NetworkError`, `TimeoutError`,
      `PermissionError` and check `res.ok`.
- [ ] Last good data cached in `storage` (well under 512 KB) and shown on start/offline.
- [ ] `open(url)` and `island.open()` are only called from `onAction` (user gesture within 10 s).
- [ ] Banners ≤ 6/min, sounds ≤ 1/s, island activities ≤ 8 and hidden when done.
- [ ] No DOM/Node APIs (`window`, `document`, `localStorage`, `process`, `Buffer`, `require`, WebSocket) and no library
      dependency that needs them; bundle well under 1 MB.

## View

- [ ] Compact holds only compact-capable nodes (`text icon pet calendarDay badge timer gauge ring progress`) and is
      short: an icon plus a few characters.
- [ ] No `alert`/`card` in compact.
- [ ] Colours via `tone` only; SF Symbol names valid.
- [ ] At most one `primary` button per view; destructive actions use `variant: "destructive"`.
- [ ] Every `action` string in the view is handled in `onAction`; unknown actions are ignored safely.
- [ ] Long lists wrapped in `ui.scroll`; tables within 8 columns / 100 rows; charts ≤ 500 values.
- [ ] Loading, empty and error states exist and read calmly.

## Compatibility

- [ ] Uses of `alert`, `card`, `iconBadge` or newer pet poses match `adanotchVersion` (an older app rejects the whole
      view).
- [ ] `notify.banner`, `notify.dismiss`, `island.open` feature-detected with `typeof … === "function"` when
      `adanotchVersion` predates them, with a `notify.island` fallback.
- [ ] `@adanotch/kit` devDependency is current; no `@deprecated` API used (the editor strikes them through).

## Privacy

- [ ] Nothing the user copies, plays, schedules or types leaves the Mac unless that is the stated purpose.
- [ ] `console` logs carry no user content or private values.

## Tests

- [ ] `test/` exists and uses `loadExtension` from `@adanotch/kit/testing`.
- [ ] Covered: first render, every action, settings change, HTTP error, `NetworkError`, `TimeoutError`, denied
      permission (`permissions: []`), subscribed events (`ext.emit`), timers (`ext.advance`), cached storage.
- [ ] Tests pass on Node 22.18+ and don't hit the real network (every fetch mocked).

## Package

- [ ] The user's `lint` output (Adanotch's own check) shows no errors and no unexplained warnings.
- [ ] The `package` script (run by the user) produces `<name>-<version>.adanotchext`; the icon image is included if the
      extension has one.
- [ ] `.gitignore` excludes `node_modules/`, `dist/`, `*.adanotchext`.
