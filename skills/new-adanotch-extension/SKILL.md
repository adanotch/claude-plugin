---
name: new-adanotch-extension
description: >
  This skill should be used when the user wants to start a new Adanotch extension from an idea: "create an Adanotch
  extension", "new Adanotch extension that shows …", "Adanotch eklentisi yap", "yeni eklenti oluştur", "scaffold an
  .adanotchext", "make a notch extension for …", "/new-adanotch-extension". It turns the idea into a working,
  tested TypeScript project (manifest, src/index.ts, tests, package.json, tsconfig) ready for `adanotch dev`.
metadata:
  version: "0.1.0"
---

# Create a new Adanotch extension

Turn an idea into a working, tested extension project. Load the `adanotch-extension-api` skill first; every API,
node and permission used must exist there. Answer the user in their own language (often Turkish); write code,
identifiers and manifest text in English unless the user asks otherwise.

## 1. Pin down the idea (ask only what is unclear)

Settle these before writing files, with one short round of questions at most:

- **What it shows** beside the notch (compact: an icon + a very short text/badge/ring) and in the open card
  (expanded).
- **Where the data comes from**: a web API (which host?), Adanotch data (battery, media, calendar, clipboard…), or
  the extension's own state.
- **What the user can do**: buttons, toggles, text input, list rows.
- **Settings** the user should control, and whether an API token is needed (→ a `secret` setting).
- **Oldest Adanotch to support**. Default to the current kit's features only when the user targets the latest app;
  otherwise avoid `alert`, `card`, `iconBadge`, newer pet poses and `notify.banner` (or feature-detect them).

Then propose, in one compact block, and continue unless the user objects:

- `id` (reverse-DNS, lowercase, 3+ parts; `local.<user>.<slug>` when there is no domain), `name`, `slots`
- the **minimum** permissions, each with one line on why it is needed
- `refresh` (`"manual"` or ≥ `"5m"` for network data; event-driven where possible)
- settings with defaults
- the view sketch: compact leading/trailing, expanded layout

## 2. Create the project

Prefer the official template when the user has the app: tell them to run `adanotch init <folder>` (or
Settings › Developer › New extension), then replace the template's sample code (a CPU monitor) as below. The template
lives in `template/` of github.com/adanotch/kit-examples; `extensions/` there has larger examples to borrow from. When working without it, or when
the template is not available, write the files directly, modelled on `references/weather-example.md`:

| File | Content |
| --- | --- |
| `manifest.json` | `$schema` line, all required fields, `main: "dist/index.js"`, `adanotchVersion: ">=0.1.0"` (or newer when newer APIs are used) |
| `package.json` | `"type": "module"`, `"private": true`, scripts `build`, `watch`, `typecheck`, `test`, `dev`, `lint`, `package` as in the example; devDependencies `@adanotch/kit`, `esbuild`, `typescript`, `@types/node` |
| `tsconfig.json` | `"types": ["@adanotch/kit"]`, `lib: ["ES2020"]`, `strict`, `noEmit`, `isolatedModules`, `include: ["src"]` |
| `test/tsconfig.json` | `"types": ["node"]`, `NodeNext`, `allowImportingTsExtensions`, `include: ["."]` |
| `src/index.ts` | typed `Settings`, one `AdanotchKit.activity<Settings>({...})` call |
| `test/index.test.ts` | the test plan from the API skill's `references/testing.md` |
| `.gitignore` | `node_modules/`, `dist/`, `*.adanotchext` |
| `README.md` | what it does, permissions and why, settings, how to develop |

Code structure for `src/index.ts`:

1. `type Settings = {...}` matching the manifest's non-secret settings.
2. Module-level state (last data, loading flag, last error) plus a storage cache key.
3. Small pure view functions: `compactView(state)`, `expandedView(state)`, `errorView(...)`.
4. A `load(ctx)` that fetches with try/catch on `NetworkError` / `TimeoutError` / `PermissionError`, checks
   `res.ok`, stores the last good result with `ctx.storage.set`.
5. `setup` subscribes to events and restores the cache; `update` returns the view; `onAction` switches on action
   names declared as a string union or constants; `onSettingsChange` clears data that depends on settings.

Keep every synchronous turn tiny (200 ms limit), use `ui.timer`/`ui.countdown` for anything that ticks, and keep
compact to one or two small nodes.

## 3. Verify

Run, in the project folder (Claude Code: run them; Cowork without a shell on the user's Mac: give the commands):

```sh
npm install
npm run typecheck
npm test
npm run build
adanotch lint .        # needs the Adanotch app's CLI on PATH
```

Fix every type error, failing test and lint error before saying the extension is ready. Lint warnings about unused
permissions or undeclared hosts are real problems: fix the manifest.

## 4. Hand over

Tell the user, briefly:

- what the extension shows and does, and the permissions it asks for
- how to try it live: turn on Settings › Developer › Developer mode, run `npm run watch` and `adanotch dev` in the
  folder, open the island; `adanotch ext <id> <command>` for commands
- what to check by hand (Claude cannot see the island): compact fits beside the notch, the card layout, the error
  state with Wi-Fi off
- how to ship: `npm run package` → `<name>-<version>.adanotchext`; suggest the `review-adanotch-extension` skill
  before publishing.

## Example

`references/weather-example.md` holds a complete small extension, file by file: a network host, typed settings, a cached result, compact +
expanded views, a refresh action, error handling and a test suite covering success, settings, HTTP and network
failures and a missing permission. Copy its structure, not its content.
