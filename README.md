# adanotch-extension-dev

A Claude plugin for writing [Adanotch](https://www.adanotch.com) extensions: TypeScript programs built on
[`@adanotch/kit`](https://github.com/adanotch/kit) that draw beside the MacBook notch.

Works in Claude Code (terminal) and the Claude desktop app.

## Skills

| Skill | Use it to |
| --- | --- |
| `adanotch-extension-api` | Loaded automatically whenever Claude works on extension code. The whole API: manifest and settings, the 14 permissions and their risk, all 32 view nodes and what fits beside the notch, events, storage, fetch, banners, test kit, runtime limits and which features need a newer Adanotch. |
| `new-adanotch-extension` | Turn an idea into the files of an extension project: manifest, `src/index.ts`, tests, `package.json`, `tsconfig.json`. Includes a complete, tested example extension, file by file. |
| `review-adanotch-extension` | Audit an extension before release (manifest, least-privilege permissions, 200 ms turns, compact slot, version compatibility, privacy, tests), fix what you approve, and prepare the release. |

Try: "Adanotch için pil durumumu gösteren bir eklenti yap", "create an Adanotch extension that shows my next
meeting", "review my Adanotch extension and package it".

## What this plugin runs, sends and fetches

Nothing of its own. The plugin is three skills (Markdown instructions) and a Markdown example; it has no hooks, MCP
servers, scripts or commands, and it sends no data anywhere.

With these skills, Claude reads and writes files in the extension folder you point it at. When that project's
dependencies are already installed, Claude may run the project's own `npm run typecheck`, `npm test` and
`npm run build` to check its work; the tests run with mocked answers and make no network requests. Claude does not
install packages or tools, download files, change Adanotch's settings, or install or load extensions into Adanotch:
the skills give you those commands to run yourself.

## Requirements

- Node 22.18+ for an extension project's tests, as `@adanotch/kit` requires
- The Adanotch app, to try and install the extensions you write

## Keeping it current

The API reference mirrors `@adanotch/kit` 0.4.x. When the kit changes, update
`skills/adanotch-extension-api/references/` from the kit's `types/`, `schema/manifest.schema.json` and
`CHANGELOG.md`, and bump this plugin's version.
