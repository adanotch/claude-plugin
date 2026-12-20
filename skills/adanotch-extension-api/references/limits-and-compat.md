# Limits, sandbox and version compatibility

## Runtime limits (enforced by the app)

| Limit | Value | Consequence |
| --- | --- | --- |
| One synchronous turn | 200 ms | strike |
| Worker memory above idle | 64 MB | strike |
| CPU | 50 % of one core averaged over 10 s | strike |
| Strikes | 3 | the extension is stopped |
| View | 2000 nodes, 32 levels | view rejected |
| Bundle (`main`) | 4 MB max, warning above 1 MB | lint error / slow start |
| storage | 512 KB | `QuotaExceededError` |
| fetch | 5 MB response, 1 MB body, 6 parallel, 120/min, 15 s default timeout | `NetworkError` / `TimeoutError` |
| Timers | 200 at once, intervals ≥ 50 ms | |
| console | 200 lines / 10 s, 2000 chars per line | dropped |
| island.show | 8 activities at once | |
| notify.banner | 6 a minute | |
| sound.play | 1 a second, 12 a minute | |
| open(url), island.open() | only within 10 s of a user action on your controls | rejected |

Keep CPU low: no tight `setInterval` re-rendering, no large synchronous JSON parsing loops, no polling faster than the
data changes. Prefer events and `refresh: "manual"` + `ctx.refresh()`.

## Privacy expectations

Adanotch keeps everything on the Mac by default. Extensions must not send clipboard, calendar, reminder or media data
anywhere unless that is the visible purpose of the extension and the description says so. Never log user content
with `console`.

## Version compatibility

`adanotchVersion` in the manifest is the oldest Adanotch app the extension supports. `@adanotch/kit`'s
`package.json › adanotch.minimumAppVersion` is the oldest app that implements the API in those types.

| Added in | What | On an older app |
| --- | --- | --- |
| kit 0.1.0 | Everything else in the API, 18 original pet poses | — |
| kit 0.2.0 | Node types `alert`, `card`, `iconBadge` | **whole view rejected** |
| kit 0.2.0 | Optional fields: badge `dot/live/icon/filled`, button `variant/size`, tabs `style`, textField `icon/hint/invalid`, picker `style: "segmented"` | ignored (safe) |
| after 0.2.0 ("Unreleased" in the kit changelog, shipped with the new island design) | `notify.banner`, `notify.dismiss`, `island.open`, `island.show({ priority: "attention" })`, 25 new pet poses | APIs: `undefined` (feature-detect); poses: **whole view rejected** |

Rules:

1. If the extension uses `alert`, `card`, `iconBadge` or a newer pose, its `adanotchVersion` must be an app that ships
   them; otherwise avoid them or build a fallback view.
2. Feature-detect newer functions: `typeof AdanotchKit.notify.banner === "function"`,
   `typeof AdanotchKit.island.open === "function"`.
3. Remove deprecated manifest keys `triggers` and `priority`.
4. When the user's project uses a newer `@adanotch/kit` than 0.4.x (see its version in `package.json`), tell the
   user this reference may be behind and check uncertain API use with them.
