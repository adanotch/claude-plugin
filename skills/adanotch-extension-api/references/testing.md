# Testing with `@adanotch/kit/testing`

`loadExtension` bundles `src/index.ts` with esbuild (IIFE, es2020, inline source map — like `npm run build`) and runs
it under Node 22.18+ on Adanotch's own runtime. Adanotch's side is played by mocks and a fake clock.

```ts
import assert from "node:assert/strict";
import { test } from "node:test";
import { loadExtension } from "@adanotch/kit/testing";

test("shows the temperature", async () => {
  const ext = await loadExtension({ mocks: { fetch: () => ({ body: { current: { temperature_2m: 18 } } }) } });
  assert.ok(ext.texts().includes("18°"));
});
```

Run: `node --test "test/**/*.test.ts"` (the `npm test` script).

## LoadOptions

| Option | Default | |
| --- | --- | --- |
| `root` | cwd | extension folder |
| `entry` | `src/index.ts` | bundled with esbuild |
| `script` | — | an already built bundle instead of `entry` |
| `manifest` | `manifest.json` in root | override for a test |
| `permissions` | all of the manifest's | **leave some out to test PermissionError paths** |
| `settings` | manifest defaults | overrides |
| `secrets` | `{}` | for `secrets.get` |
| `storage` | `{}` | initial storage |
| `clipboard` | `null` | what `readText` returns unless mocked |
| `mocks` | `system.online → true`, `system.appearance → "dark"` | see below |
| `printLogs` | false | print `console` lines |

`await loadExtension(...)` resolves after `setup()` and the first `update()`.

## Mocks

```ts
mocks: {
  fetch: (req) => ({ status: 200, body: {...} }),   // req: { url, method, headers, body }
  "system.stats": () => ({ cpuPercent: 12, ramPercent: 40, usedMemoryGB: 6, totalMemoryGB: 16 }),
  "battery.read": () => ({ percentage: 80, isCharging: false, isPluggedIn: false, hasInternalBattery: true, minutesRemaining: 200, devices: [] }),
  "clipboard.readText": () => "hello",
  "clipboard.writeText": ({ text }) => {},
  "media.nowPlaying": () => null,
  "media.control": ({ command, seconds }) => {},
  "timer.read": () => ({...}),
  "timer.control": ({ command }) => ({...}),
  "calendar.events": ({ days }) => [],
  "reminders.today": () => [],
}
```

Throw from a mock to fail the request; the error's `name` picks the class the extension sees:

```ts
fetch: () => { const e = new Error("offline"); e.name = "NetworkError"; throw e; }
```

A request without a mock fails with a message naming the missing mock.

## Driving the extension

| Call | Does |
| --- | --- |
| `ext.view` | last rendered view |
| `ext.texts(node?)` | every text: text, markdown, badges, labels, titles, alert messages, field hints |
| `ext.find(type, where?, node?)` | first node of a type, depth-first |
| `await ext.update()` | run `update()` as a refresh; rejects with its error |
| `await ext.action(action, value?)` | `onAction` then `update()` |
| `await ext.setSettings({...})` | `onSettingsChange` then `update()` |
| `await ext.emit(event, payload)` | deliver an event; throws if the extension doesn't listen |
| `await ext.command(name, data?)` | the `command` event |
| `await ext.advance(ms)` | move the fake clock; fires timers in order |
| `await ext.settle()` | wait for pending promises / renders |
| `ext.stop()` | stop timers |

## What it recorded

`messages`, `logs`, `errors` (with `during`), `requests` (fetch and every host call), `notifications`, `banners` (by
id), `islandOpens`, `activities` (by id), `storage`, `subscriptions` (event names), `opened` (URLs), `sounds`,
`clipboard`, `timerCommands`.

`requests` entries are `{ method, params }`; for fetch, `params` is `{ url, method, headers, body, timeoutMs }`:

```ts
const request = ext.requests.find((r) => r.method === "fetch")?.params as { url: string } | undefined;
assert.match(request?.url ?? "", /latitude=39\.93/);
```

Typechecking tests: the kit's globals (`console`, `URL`, `Response`…) clash with Node's, so tests get their own
`test/tsconfig.json` with `"types": ["node"]`, `"module": "NodeNext"`, `"allowImportingTsExtensions": true`, and the
extension's `tsconfig.json` includes only `src`. The template's script: `"typecheck": "tsc --noEmit && tsc --noEmit -p test"`.

An extension that calls a permissioned API in `update()` without catching fails to load without the permission;
the template tests that with `await assert.rejects(loadExtension({ permissions: [] }), /PermissionError/)`. Catching
and showing a calm state is better for network APIs, where the user can revoke a host.

## A test plan for every extension

1. First render: compact and expanded contain the expected texts/nodes.
2. Every action name used in the view: `ext.action(...)` changes state as expected.
3. Settings: `ext.setSettings` re-renders with new values; defaults come from the manifest.
4. Network: success, HTTP error (`status: 500`), `NetworkError`, `TimeoutError` → calm error view, no throw.
5. Permissions: `loadExtension({ permissions: [] })` → the extension degrades instead of crashing.
6. Events it subscribes to: `ext.emit(...)` updates the view.
7. Timers: `ext.advance(...)` instead of real waiting.
8. Storage: cached value is shown on start via `storage: {...}`.
