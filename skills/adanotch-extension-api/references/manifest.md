# manifest.json

JSON Schema: `node_modules/@adanotch/kit/manifest.schema.json`. Put `"$schema": "./node_modules/@adanotch/kit/manifest.schema.json"`
at the top for editor completion. `additionalProperties` is false: unknown keys are errors.

## Required fields

| Field | Rule | Example |
| --- | --- | --- |
| `id` | Reverse-DNS, lowercase, at least three parts: `^[a-z0-9-]+(\.[a-z0-9-]+){2,}$` | `com.acme.weather`, `local.you.my-ext` |
| `name` | 1–64 characters | `"Weather"` |
| `version` | SemVer, optional pre-release | `"1.0.0"`, `"1.1.0-beta.1"` |
| `adanotchVersion` | Adanotch app versions the extension supports; the template writes a range | `">=0.1.0"` |
| `main` | The built script, relative to the manifest, ends in `.js` | `"dist/index.js"` |
| `slots` | At least one of `compact`, `expanded`, `hud` | `["compact", "expanded"]` |
| `permissions` | Array (may be empty); see the permission table in SKILL.md | `["network:api.example.com"]` |

`hud` is accepted by the validator but undocumented in the kit; prefer `compact` and `expanded`.

## Optional fields

| Field | Rule |
| --- | --- |
| `description` | Up to 280 characters |
| `author` | Up to 80 characters |
| `license` | String |
| `refresh` | `^([1-9]\d*(s\|m\|h)\|manual)$`, at least `1s`, default `5s` |
| `settings` | Controls Adanotch shows in Settings for this extension (below) |
| `categories` | Array of strings |
| `priority`, `triggers` | **Deprecated and ignored.** Remove them; subscribe in code with `AdanotchKit.events.on`. |

## settings

Each item: `{ key, type, label, default?, options?, unit? }`, no other keys.

| `type` | `default` | Notes |
| --- | --- | --- |
| `toggle` | boolean | |
| `number` | number | `unit` shows after the field (`"min"`, `"%"`) |
| `text` | string | |
| `select` | string (an option value) | `options: [{ value, label }]` required |
| `multiselect` | string[] of option values | `options` required |
| `color` | `"#RRGGBB"` | |
| `date` | ms since 1970 | |
| `secret` | **no default** | API tokens; kept in the Keychain, **not** in `ctx.settings`. Read with `await AdanotchKit.secrets.get(key)` (null until set). |

Every non-secret setting **must** have a `default`. Values arrive typed in `ctx.settings`; type them:

```ts
type Settings = { city: string; units: "metric" | "imperial"; showFeelsLike: boolean };
AdanotchKit.activity<Settings>({ ... });
```

`adanotch lint` fails when code calls `secrets.get("x")` and no `secret` setting has key `x`.

## Example

```json
{
  "$schema": "./node_modules/@adanotch/kit/manifest.schema.json",
  "id": "com.example.weather",
  "name": "Weather",
  "version": "1.0.0",
  "adanotchVersion": ">=0.1.0",
  "main": "dist/index.js",
  "description": "Current temperature beside the notch.",
  "author": "Example",
  "slots": ["compact", "expanded"],
  "permissions": ["network:api.example.com"],
  "refresh": "15m",
  "settings": [
    { "key": "city", "type": "text", "label": "City", "default": "Istanbul" },
    {
      "key": "units",
      "type": "select",
      "label": "Units",
      "default": "metric",
      "options": [
        { "value": "metric", "label": "°C" },
        { "value": "imperial", "label": "°F" }
      ]
    }
  ]
}
```

## Packaging (.adanotchext)

`npm run package` (Adanotch's build command) zips `manifest.json`, the `main` script, the extension's icon image and `signature` (when
present) — nothing else. The icon is optional: a square PNG image whose base name is `icon`, beside `manifest.json`.
Source, tests and `node_modules` are not shipped. The bundle may be at most 4 MB (warning above 1 MB). Signed
packages carry an Ed25519 signature over `SHA256(manifest.json) || SHA256(bundle)`.
