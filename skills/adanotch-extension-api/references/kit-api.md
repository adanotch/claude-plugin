# AdanotchKit API (everything besides `ui`)

All globals; nothing to import at runtime. Async calls return Promises.

## Context (`ctx`)

| Member | |
| --- | --- |
| `ctx.extensionID` | the manifest id |
| `ctx.settings` | typed values of the settings, except those of type `"secret"` |
| `ctx.storage`, `ctx.network` | same as `AdanotchKit.storage` / `.network` |
| `ctx.render(view)` | show now; passed keys replace, `null` removes, the rest stays |
| `ctx.refresh()` | run `update()` again now (after the one in flight) |

`AdanotchKit.render(view)` is `ctx.render` for code without `ctx`.

## storage (no permission)

JSON per extension, kept across restarts, **512 KB in all**. `get<T>(key): T | null`, `set(key, value)` (undefined
removes; Dates become strings; throws `QuotaExceededError` past 512 KB), `remove(key)`, `keys()`, `clear()`. Synchronous.

## network / fetch (`network:<domain>`)

- Global `fetch(url, init)`: HTTPS only, to declared hosts (subdomains included, redirects checked too). No cookies, no
  cache. Responses ≤ 5 MB, bodies ≤ 1 MB, 6 requests at once, 120 a minute. `init.timeout` 1000–60000 ms, default
  15000. Methods: GET POST PUT PATCH DELETE HEAD. A non-string, non-URLSearchParams body is sent as JSON.
- `AdanotchKit.network.fetchJSON<T>(url, init)` = fetch + `.json()`.
- `AdanotchKit.network.isAllowed(url)`: whether fetch may reach it.
- Rejects with `NetworkError` (offline, DNS, refused, > 5 MB), `TimeoutError`, `PermissionError`. Check `res.ok`
  yourself for HTTP errors.
- Available web APIs: `Headers`, `Response` (`text/json/arrayBuffer/bytes`), `URL`, `URLSearchParams`, `TextEncoder`,
  `TextDecoder`, `atob`, `btoa`, `performance.now`, `crypto.getRandomValues`, `crypto.randomUUID`, `structuredClone`
  (JSON-only), `setTimeout/setInterval` (≤ 200 timers, intervals ≥ 50 ms), `queueMicrotask`, `console` (to
  Adanotch's developer log and its live reload; 200 lines / 10 s, 2000 chars each). No `localStorage`, `document`,
  `window`, `process`, `Buffer`, `require`, WebSocket or EventSource.

## island (no permission)

- `island.show({ id, compact?, expanded?, duration?, priority? })`: extra activities beside the notch (one per running
  timer, a toast…). Same `id` updates. ≤ 8 at a time. `duration` 1–60 s, else until `hide(id)`.
  `priority: "attention"` (later Adanotch versions) for something waiting on the user.
- `island.hide(id)`.
- `island.open()` (later Adanotch versions): opens the island on your card, **only within 10 s of the user using one of your
  controls or banner buttons**.

## notify (`notifications`)

- `notify.island({ text, icon?, tone?, duration?: 1–15 })`: short toast. Works on every app version.
- `notify.banner({ id?, title (≤80), subtitle? (≤120), icon?, tone?, priority?: "news"|"normal", duration?: 2–30, buttons?: ≤2 × { label, action, value?, primary? } })` (later Adanotch versions): banner under the notch with
  the extension's name. ≤ 6 a minute. Without buttons a click opens your card. `news` waits during a Focus.
- `notify.dismiss(id?)` (later Adanotch versions).
- Feature-detect: `if (typeof AdanotchKit.notify.banner === "function") … else AdanotchKit.notify.island(…)`.

## events

`const off = AdanotchKit.events.on(name, (payload, ctx) => { … })`; subscribe in `setup`. Throws `PermissionError`
without the event's permission. `events.off(name, handler)`.

| Event | Permission | Payload |
| --- | --- | --- |
| `media.change` | media.read | `NowPlaying \| null` |
| `battery.change` | battery.read | `BatteryState` |
| `calendar.change` | calendar.read | `null` (read `calendar.events()` again) |
| `reminders.change` | reminders.read | `null` |
| `clipboard.change` | clipboard.read | `{ text \| null, kind: "text"\|"link"\|"color"\|"other", color?, sourceApp?: { id, name } }`. Copies marked concealed or transient, and copies from apps the user excluded, are never delivered. |
| `device.change` | devices.read (+ Connections or Device events module on) | `{ kind: "bluetooth"\|"network"\|"vpn"\|"display"\|"volume", action, name \| null, deviceKind?, interface?, width?, height? }` |
| `timer.change` | timer.read (+ Timer module on) | `TimerState` |
| `network.change` | — | `{ online }` |
| `system.wake`, `system.sleep` | — | `null` |
| `appearance.change` | — | `{ appearance: "light"\|"dark" }` |
| `command` | — | `{ name, data }` sent from Adanotch's command line or a Shortcuts link to the extension |

## System data

| Call | Permission | Returns |
| --- | --- | --- |
| `system.stats()` | system.stats | `{ cpuPercent, ramPercent, usedMemoryGB, totalMemoryGB }` |
| `system.isOnline()` | — | boolean |
| `system.appearance()` | — | `"light" \| "dark"` |
| `battery.read()` | battery.read | `{ percentage, isCharging, isPluggedIn, hasInternalBattery, minutesRemaining \| null, devices: [{ name, percentage }] }` |
| `clipboard.readText()` | clipboard.read | `string \| null` |
| `clipboard.writeText(text)` | clipboard.write | ≤ 1 MB |
| `media.nowPlaying()` | media.read (Music module on) | `{ title, artist, album, duration, elapsed, isPlaying, app } \| null` |
| `media.play/pause/toggle/next/previous/seek(s)` | media.control | |
| `timer.read()` | timer.read (Timer module on) | `TimerState { mode, isBreak, isRunning, remainingSeconds, endsAt \| null, cycle, completedCycles }` |
| `timer.start/pause/reset/skip()`, `timer.select(mode)` | timer.control | new `TimerState`; modes `focus25 focus50 shortBreak5 longBreak15` |
| `calendar.events({ days? })` | calendar.read (+ app calendar access) | `[{ id, title, calendar, start, end, meetingURL \| null, attendees }]` (ms) |
| `reminders.today()` | reminders.read (+ app reminders access) | `[{ id, title, list, due \| null, isCompleted, isOverdue }]` |
| `secrets.get(key)` | — (needs a `secret` setting) | `string \| null` |
| `sound.play(name)` | — | `Basso Blow Bottle Frog Funk Glass Hero Morse Ping Pop Purr Sosumi Submarine Tink`; ≤ 1/s, 12/min; silent if the user turned sound effects off |
| `open(url)` | — | `https://` or `mailto:` only, **within 10 s of the user using one of your controls** |

## Errors (globals)

`PermissionError` (missing or revoked permission), `NetworkError`, `TimeoutError`, `QuotaExceededError`. Use
`instanceof` to branch.
