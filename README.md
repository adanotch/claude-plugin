# adanotch-extension-dev

A Claude plugin for writing [Adanotch](https://www.adanotch.com) extensions: TypeScript programs built on
[`@adanotch/kit`](https://github.com/adanotch/kit) that draw beside the MacBook notch.

Works in Claude Code (terminal) and the Claude desktop app.

## Skills

| Skill | Use it to |
| --- | --- |
| `adanotch-extension-api` | Loaded automatically whenever Claude works on extension code. The whole API: manifest and settings, the 14 permissions and their risk, all 32 view nodes and what fits beside the notch, events, storage, fetch, banners, test kit, runtime limits and which features need a newer Adanotch. |
| `new-adanotch-extension` | Turn an idea into a working project: manifest, `src/index.ts`, tests, `package.json`, `tsconfig.json`. Includes a complete, tested example extension, file by file. |
| `review-adanotch-extension` | Audit an extension before release (manifest, least-privilege permissions, 200 ms turns, compact slot, version compatibility, privacy, tests), fix what you approve, and build the `.adanotchext`. |

Try: "Adanotch için GitHub PR'larımı gösteren bir eklenti yap", "create an Adanotch extension that shows my next
meeting", "review my Adanotch extension and package it".

## What this plugin runs, sends and fetches

The plugin contains only skills (Markdown instructions) and an example extension project. It has no hooks, no MCP
servers and no scripts of its own, and it sends no data anywhere.

When you ask for it, Claude may run these commands in your extension folder, on your machine: `npm install` (fetches
`@adanotch/kit`, `esbuild`, `typescript` and `@types/node` from the npm registry), `npm run typecheck`, `npm test`
(runs your extension under Node with mocked network answers; tests make no real requests), `npm run build`, and the
Adanotch app's own CLI: `adanotch init` (downloads the official template from github.com/adanotch/kit-examples),
`adanotch dev` (pushes your build to the Adanotch app on `127.0.0.1:41920`), `adanotch lint` and `adanotch build`
(write a `.adanotchext` file next to your project). Nothing is published or uploaded without your explicit request.

## Requirements

- Node 22.18+ (the kit's test harness)
- The Adanotch app with Settings › Developer › Developer mode on (the `adanotch` command installs from Terminal
  Command on the same page), for `adanotch dev`, `adanotch lint` and
  `adanotch build`

## Keeping it current

The API reference mirrors `@adanotch/kit` 0.4.x. When the kit changes, update
`skills/adanotch-extension-api/references/` from the kit's `types/`, `schema/manifest.schema.json` and
`CHANGELOG.md`, and bump this plugin's version.
