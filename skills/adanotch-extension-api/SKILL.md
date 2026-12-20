---
name: adanotch-extension-api
description: >
  This skill should be used whenever Claude writes, edits, debugs or explains code for an Adanotch extension: a
  TypeScript program that uses the `AdanotchKit` global or `@adanotch/kit`, has a `manifest.json` with `slots` and
  `permissions`, or is packaged as `.adanotchext`. Trigger phrases include "Adanotch extension", "Adanotch eklentisi",
  "AdanotchKit", "`@adanotch/kit`", "adanotch dev", "adanotch lint", "manifest.json permissions", "compact slot",
  "notch extension", "çentik eklentisi", "ui.list", "notify.banner", "island.show", "loadExtension".
metadata:
  version: "0.1.0"
  kit-version: "0.4.x"
---

# Adanotch extension API

Adanotch is a macOS notch ("island") app. A third-party extension is a TypeScript program bundled by esbuild into one
IIFE JavaScript file. It runs in its own process on JavaScriptCore (no DOM, no Node, no `require`, no npm packages
that need either) and draws a declarative view that Adanotch renders with its own design system.

Never invent an API. Everything an extension can call is in the `@adanotch/kit` types summarised here and in
`references/`. When something is not listed, say it does not exist and suggest the closest real API, or a feature
request at https://github.com/adanotch/kit/issues.

## Project shape

```
my-extension/
├── manifest.json        # id, name, version, adanotchVersion, main, slots, permissions, settings, refresh
├── src/index.ts         # calls AdanotchKit.activity({...}) once at top level
├── test/*.test.ts       # node:test + loadExtension from @adanotch/kit/testing
├── test/tsconfig.json   # "types": ["node"] for typechecking the tests
├── dist/index.js        # the build; what Adanotch runs
├── (icon image)         # optional; a square PNG in the folder root, packaged with the extension
├── package.json         # devDependencies: @adanotch/kit, esbuild, typescript
└── tsconfig.json        # "types": ["@adanotch/kit"], "lib": ["ES2020"], "strict": true, "noEmit": true
```

- `manifest.main` points at the built bundle (`dist/index.js` in the official template), never at the `.ts` file.
- Build: `esbuild src/index.ts --bundle --format=iife --target=es2020 --sourcemap=inline --outfile=dist/index.js`
  (the test kit bundles the same way).
- The official template is `template/` in github.com/adanotch/kit-examples; `extensions/` there holds complete
  examples (battery-health, world-clock, quick-list, github-hub). Match their conventions.
- Node 22.18+ is required for the test kit (it runs `.ts` tests natively).

## The lifecycle

```ts
type Settings = { city: string };
const { ui } = AdanotchKit;

AdanotchKit.activity<Settings>({
  async setup(ctx) {}, // once: subscribe to events, start timers, load cached state
  async update(ctx) {
    // build and return the view; runs after setup, on every manifest `refresh`, after onAction,
    // after onSettingsChange and on ctx.refresh(). Overlapping runs merge.
    return { compact: { leading: ui.icon("cloud.sun.fill"), trailing: ui.text("18°") }, expanded: ui.text("…") };
  },
  async onAction(action, ctx, value) {}, // a control with this `action` was used; update() runs right after
  async onSettingsChange(ctx) {}, // ctx.settings already has the new values; update() runs right after
});
```

Rules that matter:

- Call `AdanotchKit.activity` exactly once, at top level. A bundle that never calls it fails to load.
- A synchronous stretch of code ("turn") may take **200 ms at most**; three violations (time, memory, CPU) stop the
  extension. Await network calls and timers; never busy-wait or do heavy loops in one turn.
- Keep state in module-level variables or `ctx.storage`; `update()` must be a pure-ish function of that state.
- `refresh` in the manifest controls how often `update()` runs on its own (`"5s"` default, `"10m"`, `"1h"`,
  `"manual"`). Use `"manual"` or a long interval for anything that hits the network; drive changes from events,
  actions and `ctx.refresh()`.
- `ctx.render(view)` shows a partial view immediately (keys replace, `null` removes); use it for loading states.

## The view

`View = { compact?: { leading?, trailing? } | null, expanded?: Node | null }`. At most 2000 nodes, 32 levels deep.

- **compact** (closed island, beside the notch) only accepts: `text`, `icon`, `pet`, `calendarDay`, `badge`, `timer`,
  `gauge` (drawn as "42%"), `ring`, `progress` (both drawn as a small ring). Keep it to an icon + a very short text.
- **expanded** (open island card) accepts any node. Build with `AdanotchKit.ui.*` builders, not object literals.
- Colour is semantic only: `tone` is `default | secondary | accent | success | warning | danger`. There are no raw
  colours except `swatch` and a list item's `swatch`. Icons are SF Symbols names.
- `stack`, `card` and `grid` skip `null | undefined | false` children, so `flag && ui.text(...)` is fine for a
  boolean `flag`. With a string or number use `value !== null && …` or `value ? … : null`: `"" && node` is `""`,
  which strict TypeScript rejects.
- Interactive nodes (`button`, `toggle`, `slider`, `textField`, `textArea`, `picker`, `datePicker`, `card` with
  `action`, `list` items with `action` or `buttons`, `alert.button`) call `onAction(action, ctx, value)`.
- `timer` and `countdown` count on their own; do not re-render every second to animate time.

Full node catalogue with every option: `references/view-nodes.md`.

## Permissions

Declare every capability in `manifest.permissions`; the user approves each one and sees its risk level. Calling an
API without its permission throws `PermissionError`. Ask for the minimum.

| Permission | Risk | Unlocks |
| --- | --- | --- |
| `system.stats` | low | `system.stats()` |
| `battery.read` | low | `battery.read()`, `battery.change` |
| `notifications` | low | `notify.island()`, `notify.banner()` |
| `timer.read` | low | `timer.read()`, `timer.change` |
| `timer.control` | medium | `timer.start/pause/reset/skip/select` |
| `media.read` | medium | `media.nowPlaying()`, `media.change` |
| `media.control` | medium | `media.play/pause/toggle/next/previous/seek` |
| `calendar.read` | medium | `calendar.events()`, `calendar.change` |
| `reminders.read` | medium | `reminders.today()`, `reminders.change` |
| `devices.read` | medium | `device.change` |
| `clipboard.write` | medium | `clipboard.writeText()` |
| `files.drop` | medium | Reserved by the app; the kit exposes no API for it yet. Do not use it. |
| `clipboard.read` | high | `clipboard.readText()`, `clipboard.change` |
| `network:<domain>` | high | `fetch` / `network.fetchJSON` / `ui.image` to that host and its subdomains, HTTPS only |

No permission needed: `storage`, `island.show/hide/open`, `system.isOnline/appearance`, `sound.play`, `open(url)`,
`secrets.get`, events `network.change`, `system.wake/sleep`, `appearance.change`, `command`.

Manifest fields, settings types and validation rules: `references/manifest.md`.

## Everything else on AdanotchKit

`storage` (512 KB JSON), `network.fetchJSON/isAllowed`, global `fetch` (HTTPS, declared hosts, 5 MB, 6 at once,
120/min, 15 s default timeout), `island.show/hide/open`, `events.on/off`, `system`, `battery`, `clipboard`, `notify`,
`media`, `timer`, `calendar`, `reminders`, `secrets.get`, `sound.play`, `open(url)`. Signatures, payloads, limits and
the error classes: `references/kit-api.md`.

## Compatibility with older Adanotch versions

Some nodes and APIs need a newer Adanotch app. An older app **rejects the whole view** that holds an unknown node type
(`alert`, `card`, `iconBadge`, and pet poses added after 0.1.0). Before using them, check the extension's
`adanotchVersion` and feature-detect APIs (`typeof AdanotchKit.notify.banner === "function"`, else fall back to
`notify.island`). Details: `references/limits-and-compat.md`.

## Testing

Use `loadExtension` from `@adanotch/kit/testing` with `node:test`; it bundles `src/index.ts` and runs it on
Adanotch's real runtime with mocked answers and a fake clock. Every extension should have tests for its first render,
each action, settings changes, network failures and missing permissions. API and patterns:
`references/testing.md`.

## Developer loop (the `adanotch` CLI ships with the app)

1. Turn on **Settings › Developer › Developer mode** in Adanotch; install the `adanotch` command from **Terminal
   Command** on the same page if it is missing.
2. `adanotch init <folder>` (or Settings › Developer › New extension) creates a project from the official template.
3. `npm run watch` rebuilds `dist/index.js` on save; `adanotch dev` loads the folder into Adanotch, reloads on every
   build (over `127.0.0.1:41920`) and streams `console` output to the terminal. Without developer mode, a folder can
   be loaded with Settings › Extensions › Load Folder.
4. `adanotch ext <id> <command> [json]` sends a `command` event to the running extension.
5. `adanotch lint [folder]` checks the manifest, bundle size and permission/host mismatches.
6. `adanotch build [folder] [--out file]` writes `<name>-<version>.adanotchext` to share or install via
   Settings › Extensions › Install extension…

Claude cannot see the island. After changes, say what the user should check by hand in Adanotch.

## Writing style for extension code

- Strict TypeScript; type the settings: `AdanotchKit.activity<Settings>({...})`.
- Catch `NetworkError`, `TimeoutError` and `PermissionError` around every request and show a calm state (an `alert`
  in expanded, an icon in compact) rather than throwing out of `update()`.
- Cache the last good result in `ctx.storage` so the island has something to show after a restart or offline.
- Short, friendly copy. One `primary` button per view at most.
- No secrets in code or `storage`: declare a `"type": "secret"` setting and read it with `AdanotchKit.secrets.get`.
