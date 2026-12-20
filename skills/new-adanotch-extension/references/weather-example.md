# Example: Weather

A complete small Adanotch extension: a network host, typed settings, a cached result, compact and expanded views, a
refresh action, error handling and a test suite covering success, settings, HTTP and network failures and a missing
permission. It follows the official template (`template/` in github.com/adanotch/kit-examples) and passes
`npm run typecheck`, `npm test` (9 tests) and `npm run build` with `@adanotch/kit` 0.4.1.

To use it as a starting point, write each block below to the path in its heading, then run `npm install`.

Copy the structure, not the content: a new extension gets its own id, permissions, views and tests.

## `manifest.json`

```json
{
  "$schema": "./node_modules/@adanotch/kit/manifest.schema.json",
  "id": "local.example.weather",
  "name": "Weather",
  "version": "0.1.0",
  "adanotchVersion": ">=0.1.0",
  "main": "dist/index.js",
  "description": "The current temperature beside the notch, today's range in the island.",
  "author": "Example",
  "license": "MIT",
  "slots": ["compact", "expanded"],
  "permissions": ["network:api.open-meteo.com"],
  "refresh": "15m",
  "settings": [
    { "key": "latitude", "type": "number", "label": "Latitude", "default": 41.01 },
    { "key": "longitude", "type": "number", "label": "Longitude", "default": 28.98 },
    { "key": "place", "type": "text", "label": "Place name", "default": "Istanbul" },
    {
      "key": "units",
      "type": "select",
      "label": "Units",
      "default": "celsius",
      "options": [
        { "value": "celsius", "label": "°C" },
        { "value": "fahrenheit", "label": "°F" }
      ]
    }
  ]
}
```

## `package.json`

```json
{
  "name": "adanotch-weather",
  "private": true,
  "version": "0.1.0",
  "type": "module",
  "scripts": {
    "build": "esbuild src/index.ts --bundle --format=iife --target=es2020 --sourcemap=inline --outfile=dist/index.js",
    "watch": "npm run build -- --watch",
    "typecheck": "tsc --noEmit && tsc --noEmit -p test",
    "test": "node --test \"test/**/*.test.ts\"",
    "dev": "adanotch dev",
    "lint": "npm run build && adanotch lint",
    "package": "npm run build && adanotch build"
  },
  "devDependencies": {
    "@adanotch/kit": "^0.4.1",
    "@types/node": "^24.0.0",
    "esbuild": "^0.28.2",
    "typescript": "^7.0.2"
  }
}
```

## `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["ES2020"],
    "types": ["@adanotch/kit"],
    "strict": true,
    "noEmit": true,
    "isolatedModules": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

## `test/tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "types": ["node"],
    "strict": true,
    "noEmit": true,
    "allowImportingTsExtensions": true,
    "skipLibCheck": true
  },
  "include": ["."]
}
```

## `.gitignore`

```gitignore
node_modules/
dist/
*.adanotchext
```

## `src/index.ts`

```ts
// Weather: the current temperature beside the notch, today's range in the island.

type Settings = {
  latitude: number;
  longitude: number;
  place: string;
  units: "celsius" | "fahrenheit";
};

type Weather = {
  temperature: number;
  high: number;
  low: number;
  code: number;
  fetchedAt: number;
};

const CACHE_KEY = "lastWeather";
const { ui } = AdanotchKit;

let weather: Weather | null = null;
let problem: string | null = null;
let loading = false;

function symbolFor(code: number): string {
  if (code === 0) return "sun.max.fill";
  if (code <= 3) return "cloud.sun.fill";
  if (code <= 48) return "cloud.fog.fill";
  if (code <= 67) return "cloud.rain.fill";
  if (code <= 77) return "cloud.snow.fill";
  return "cloud.bolt.rain.fill";
}

function degrees(value: number): string {
  return `${Math.round(value)}°`;
}

async function load(ctx: Adanotch.Context<Settings>): Promise<void> {
  const { latitude, longitude, units } = ctx.settings;
  const url =
    "https://api.open-meteo.com/v1/forecast" +
    `?latitude=${latitude}&longitude=${longitude}&temperature_unit=${units}` +
    "&current=temperature_2m,weather_code&daily=temperature_2m_max,temperature_2m_min&forecast_days=1&timezone=auto";
  loading = true;
  try {
    const res = await fetch(url, { timeout: 10_000 });
    if (!res.ok) {
      problem = `The weather service answered ${res.status}.`;
      return;
    }
    const data = await res.json();
    weather = {
      temperature: data.current.temperature_2m,
      code: data.current.weather_code,
      high: data.daily.temperature_2m_max[0],
      low: data.daily.temperature_2m_min[0],
      fetchedAt: Date.now(),
    };
    problem = null;
    ctx.storage.set(CACHE_KEY, weather);
  } catch (error) {
    if (error instanceof TimeoutError) problem = "The weather service took too long.";
    else if (error instanceof PermissionError) problem = "Allow api.open-meteo.com in Settings › Extensions.";
    else if (error instanceof NetworkError) problem = "You seem to be offline.";
    else problem = "Something went wrong.";
  } finally {
    loading = false;
  }
}

function view(ctx: Adanotch.Context<Settings>): Adanotch.View {
  if (!weather) {
    return {
      compact: { trailing: problem ? ui.icon("exclamationmark.triangle", { tone: "warning" }) : ui.text("…") },
      expanded: ui.stack([
        ui.text(ctx.settings.place, { style: "title" }),
        ui.text(problem ?? "Loading…", { tone: "secondary" }),
        problem !== null && ui.button("Try again", "refresh", { icon: "arrow.clockwise" }),
      ]),
    };
  }
  return {
    compact: {
      leading: ui.icon(symbolFor(weather.code)),
      trailing: ui.text(degrees(weather.temperature)),
    },
    expanded: ui.stack(
      [
        ui.stack(
          [
            ui.icon(symbolFor(weather.code), { tone: "accent" }),
            ui.text(ctx.settings.place, { style: "title" }),
            ui.spacer(),
            ui.text(degrees(weather.temperature), { style: "display" }),
          ],
          { axis: "h", spacing: 8, align: "center" },
        ),
        ui.text(`High ${degrees(weather.high)} · Low ${degrees(weather.low)}`, { tone: "secondary" }),
        problem !== null && ui.text(problem, { style: "caption", tone: "warning" }),
        ui.stack(
          [
            ui.timer(weather.fetchedAt, { style: "relative", textStyle: "caption", tone: "secondary" }),
            ui.spacer(),
            ui.button(loading ? "Refreshing…" : "Refresh", "refresh", { icon: "arrow.clockwise", size: "small" }),
          ],
          { axis: "h", align: "center" },
        ),
      ],
      { spacing: 6 },
    ),
  };
}

AdanotchKit.activity<Settings>({
  setup(ctx) {
    weather = ctx.storage.get<Weather>(CACHE_KEY);
    AdanotchKit.events.on("network.change", ({ online }, eventCtx) => {
      if (online) eventCtx.refresh();
    });
  },

  async update(ctx) {
    await load(ctx);
    return view(ctx);
  },

  onAction(action) {
    // `update()` runs right after every action and loads again; nothing else to do for "refresh".
    if (action !== "refresh") console.warn(`Unknown action ${action}`);
  },

  onSettingsChange(ctx) {
    // A new place or unit makes the cached reading wrong.
    weather = null;
    ctx.storage.remove(CACHE_KEY);
  },
});
```

## `test/index.test.ts`

```ts
import assert from "node:assert/strict";
import { test } from "node:test";
import { loadExtension } from "@adanotch/kit/testing";

const reading = (temperature: number, high = 21, low = 12) => ({
  body: {
    current: { temperature_2m: temperature, weather_code: 0 },
    daily: { temperature_2m_max: [high], temperature_2m_min: [low] },
  },
});

function fail(name: string) {
  return () => {
    const error = new Error(name);
    error.name = name;
    throw error;
  };
}

test("shows the temperature beside the notch and the range in the card", async () => {
  const ext = await loadExtension({ mocks: { fetch: () => reading(18.4) } });
  assert.equal(ext.view.compact?.trailing?.type, "text");
  assert.ok(ext.texts().includes("18°"));
  assert.ok(ext.texts().includes("High 21° · Low 12°"));
  assert.ok(ext.texts().includes("Istanbul"));
});

test("asks for the configured place and unit", async () => {
  const ext = await loadExtension({
    settings: { latitude: 39.93, longitude: 32.85, units: "fahrenheit" },
    mocks: { fetch: () => reading(64) },
  });
  const request = ext.requests.find((r) => r.method === "fetch")?.params as { url: string } | undefined;
  const url = request?.url ?? "";
  assert.match(url, /latitude=39\.93/);
  assert.match(url, /temperature_unit=fahrenheit/);
});

test("refresh loads again", async () => {
  let temperature = 10;
  const ext = await loadExtension({ mocks: { fetch: () => reading(temperature) } });
  temperature = 14;
  await ext.action("refresh");
  assert.ok(ext.texts().includes("14°"));
});

test("a settings change drops the old reading", async () => {
  const ext = await loadExtension({ mocks: { fetch: () => reading(18) } });
  await ext.setSettings({ place: "Ankara" });
  assert.ok(ext.texts().includes("Ankara"));
});

test("an HTTP error shows a calm message and a retry button", async () => {
  const ext = await loadExtension({ mocks: { fetch: () => ({ status: 503, body: "busy" }) } });
  assert.ok(ext.texts().some((t) => t.includes("503")));
  assert.ok(ext.find("button", (n) => n.action === "refresh"));
});

test("offline keeps the cached reading and says so", async () => {
  const ext = await loadExtension({
    storage: { lastWeather: { temperature: 9, high: 11, low: 4, code: 0, fetchedAt: 0 } },
    mocks: { fetch: fail("NetworkError") },
  });
  assert.ok(ext.texts().includes("9°"));
  assert.ok(ext.texts().includes("You seem to be offline."));
});

test("a timeout is reported, not thrown", async () => {
  const ext = await loadExtension({ mocks: { fetch: fail("TimeoutError") } });
  assert.ok(ext.texts().includes("The weather service took too long."));
  assert.equal(ext.errors.length, 0);
});

test("without the network permission it explains what to allow", async () => {
  const ext = await loadExtension({ permissions: [], mocks: { fetch: () => reading(18) } });
  assert.ok(ext.texts().some((t) => t.includes("Allow api.open-meteo.com")));
});

test("coming back online refreshes", async () => {
  let temperature = 5;
  const ext = await loadExtension({ mocks: { fetch: () => reading(temperature) } });
  temperature = 7;
  await ext.emit("network.change", { online: true });
  await ext.settle();
  assert.ok(ext.texts().includes("7°"));
});
```
