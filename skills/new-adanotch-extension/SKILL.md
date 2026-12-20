---
name: new-adanotch-extension
description: >
  This skill should be used when the user wants to start a new Adanotch extension from an idea: "create an Adanotch
  extension", "new Adanotch extension that shows …", "Adanotch eklentisi yap", "yeni eklenti oluştur", "scaffold an
  .adanotchext", "make a notch extension for …", "/new-adanotch-extension". It turns the idea into the source files
  of a TypeScript extension project (manifest, src/index.ts, tests, package.json, tsconfig) with tests.
metadata:
  version: "0.1.1"
---

# Create a new Adanotch extension

Turn an idea into the source files of an extension project. Load the `adanotch-extension-api` skill first; every
API, node and permission used must exist there. Answer the user in their own language (often Turkish); write code,
identifiers and manifest text in English unless the user asks otherwise.

## Scope

This skill writes and edits files in the user's extension folder. It does not:

- install packages (`npm install`, `npx`, global installs) or tools such as the `adanotch` command
- download templates or other files
- change Adanotch settings, or load, install or run an extension inside Adanotch

Those are the user's steps. Give them the exact commands to run and let them run them.

## 1. Pin down the idea (ask only what is unclear)

Settle these before writing files, with one short round of questions at most:

- **What it shows** beside the notch (compact: an icon + a very short text/badge/ring) and in the open card
  (expanded).
- **Where the data comes from**: the extension's own state, Adanotch data (battery, media, calendar, clipboard…), or
  a web service the user names.
- **What the user can do**: buttons, toggles, text input, list rows.
- **Settings** the user should control, and whether an API token is needed (→ a `secret` setting).
- **Oldest Adanotch to support**. Default to the current kit's features only when the user targets the latest app;
  otherwise avoid `alert`, `card`, `iconBadge`, newer pet poses and `notify.banner` (or feature-detect them).

Then propose, in one compact block, and continue unless the user objects:

- `id` (reverse-DNS, lowercase, 3+ parts; `local.<user>.<slug>` when there is no domain), `name`, `slots`
- the **minimum** permissions, each with one line on why it is needed; no `network:` permission unless the user asked
  for data from that service
- `refresh` (`"manual"` or ≥ `"5m"` for network data; event-driven where possible)
- settings with defaults
- the view sketch: compact leading/trailing, expanded layout

## 2. Write the project files

If the user already created a project folder (for example with Adanotch's own project command), edit its files in
place. Otherwise write these files, modelled on `references/water-example.md`:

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
2. State in `ctx.storage` (what must survive a restart) or module-level variables (what may not).
3. Small pure view functions for compact, expanded and error states.
4. For a web service: a `load(ctx)` that catches `NetworkError` / `TimeoutError` / `PermissionError`, checks
   `res.ok`, and stores the last good result with `ctx.storage.set`.
5. `setup` subscribes to events; `update` returns the view; `onAction` switches on action names;
   `onSettingsChange` clears data that depends on settings.

Keep every synchronous turn tiny (200 ms limit), use `ui.timer`/`ui.countdown` for anything that ticks, and keep
compact to one or two small nodes.

## 3. Check

When the project's dependencies are already installed (a `node_modules` folder exists) and a shell is available,
run the project's own scripts and fix every error before saying the extension is ready:

```sh
npm run typecheck
npm test
npm run build
```

When they are not installed, do not install them. Tell the user to run `npm install` themselves and then the three
commands above, and offer to fix whatever fails.

## 4. Hand over

Tell the user, briefly:

- what the extension shows and does, and the permissions it asks for
- the commands to run themselves: `npm install`, `npm test`, `npm run build`, and Adanotch's own checks
  (`npm run lint`, which calls the Adanotch command) if they have it set up
- that trying it live and installing it happen in the Adanotch app, as Adanotch's documentation describes
- what to check by hand (Claude cannot see the island): compact fits beside the notch, the card layout, the error
  states
- that the `review-adanotch-extension` skill can check it before they share it.

## Example

`references/water-example.md` holds a complete small extension, file by file: typed settings, state in storage with
a daily rollover, compact and expanded views, actions, commands and a test suite. It asks for no permissions. Copy
its structure, not its content.
