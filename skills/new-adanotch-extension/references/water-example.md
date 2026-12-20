# Example: Water

A complete small Adanotch extension that counts today's glasses of water. It asks for no permissions and makes no
network requests. It shows typed settings, state kept in `storage` with a daily rollover, compact and expanded views,
actions, commands from outside, and a test suite. It passes `npm run typecheck`, `npm test` (9 tests) and
`npm run build` with `@adanotch/kit` 0.4.1.

Use it as a pattern for structure: a new extension gets its own id, permissions, views and tests. For an extension
that needs data from a web service, add the `network:` permission and the error handling that
`adanotch-extension-api` describes (catch `NetworkError`, `TimeoutError`, `PermissionError`, check `res.ok`, cache
the last good result).

## `manifest.json`

```json
{
  "$schema": "./node_modules/@adanotch/kit/manifest.schema.json",
  "id": "local.example.water",
  "name": "Water",
  "version": "0.1.0",
  "adanotchVersion": ">=0.1.0",
  "main": "dist/index.js",
  "description": "Count today's glasses of water beside the notch. Works offline and asks for no permissions.",
  "author": "Example",
  "license": "MIT",
  "slots": ["compact", "expanded"],
  "permissions": [],
  "refresh": "10m",
  "settings": [
    { "key": "goal", "type": "number", "label": "Daily goal", "default": 8, "unit": "glasses" },
    { "key": "showProgress", "type": "toggle", "label": "Show progress ring beside the notch", "default": false }
  ]
}
```

## `package.json`

```json
{
  "name": "adanotch-water",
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
// Water: count today's glasses beside the notch. No permissions, no network; state lives in storage.

type Settings = {
  goal: number;
  showProgress: boolean;
};

type Day = { date: string; count: number };

const KEY = "today";
const { ui } = AdanotchKit;

/** The local calendar day, e.g. "2026-12-20". */
function today(): string {
  const now = new Date();
  const month = String(now.getMonth() + 1).padStart(2, "0");
  const day = String(now.getDate()).padStart(2, "0");
  return `${now.getFullYear()}-${month}-${day}`;
}

/** Today's count; a stored count from an earlier day starts over at zero. */
function read(ctx: Adanotch.Context<Settings>): Day {
  const stored = ctx.storage.get<Day>(KEY);
  const date = today();
  return stored && stored.date === date ? stored : { date, count: 0 };
}

function write(ctx: Adanotch.Context<Settings>, count: number): void {
  ctx.storage.set(KEY, { date: today(), count: Math.max(0, Math.min(99, Math.round(count))) });
}

function percent(count: number, goal: number): number {
  return goal > 0 ? Math.min(100, Math.round((count / goal) * 100)) : 0;
}

function view(ctx: Adanotch.Context<Settings>): Adanotch.View {
  const { count } = read(ctx);
  const goal = Math.max(1, Math.round(ctx.settings.goal));
  const done = count >= goal;
  const tone: Adanotch.Tone = done ? "success" : "accent";

  return {
    compact: {
      leading: ui.icon("drop.fill", { tone }),
      trailing: ctx.settings.showProgress ? ui.ring(percent(count, goal), { tone }) : ui.text(`${count}/${goal}`),
    },
    expanded: ui.stack(
      [
        ui.stack(
          [
            ui.ring(percent(count, goal), { label: "Today", tone }),
            ui.stack(
              [
                ui.text(`${count} of ${goal} glasses`, { style: "title" }),
                done
                  ? ui.badge("Goal reached", { tone: "success", icon: "checkmark" })
                  : ui.text(`${goal - count} to go`, { tone: "secondary" }),
              ],
              { spacing: 4 },
            ),
          ],
          { axis: "h", spacing: 12, align: "center" },
        ),
        ui.stack(
          [
            ui.button("Add a glass", "add", { icon: "plus", variant: "primary" }),
            ui.button("Undo", "remove", { icon: "minus", variant: "secondary", size: "small" }),
            ui.spacer(),
            count > 0 && ui.button("Reset", "reset", { variant: "destructive", size: "small" }),
          ],
          { axis: "h", spacing: 8, align: "center" },
        ),
      ],
      { spacing: 10 },
    ),
  };
}

AdanotchKit.activity<Settings>({
  setup(ctx) {
    // `adanotch ext local.example.water add 2`, or adanotch://ext/local.example.water/add?data=2 from Shortcuts
    AdanotchKit.events.on("command", ({ name, data }) => {
      const { count } = read(ctx);
      if (name === "add") write(ctx, count + (typeof data === "number" ? data : 1));
      else if (name === "reset") write(ctx, 0);
      else return;
      ctx.refresh();
    });
  },

  update(ctx) {
    return view(ctx);
  },

  onAction(action, ctx) {
    const { count } = read(ctx);
    if (action === "add") write(ctx, count + 1);
    else if (action === "remove") write(ctx, count - 1);
    else if (action === "reset") write(ctx, 0);
  },
});
```

## `test/index.test.ts`

```ts
import assert from "node:assert/strict";
import { test } from "node:test";
import { loadExtension } from "@adanotch/kit/testing";

function todayKey(): string {
  const now = new Date();
  return `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, "0")}-${String(now.getDate()).padStart(2, "0")}`;
}

test("starts at zero, beside the notch and in the card", async () => {
  const ext = await loadExtension();
  assert.equal(ext.view.compact?.trailing?.value, "0/8");
  assert.ok(ext.texts().includes("0 of 8 glasses"));
  assert.ok(ext.texts().includes("8 to go"));
  assert.equal(ext.find("button", (n) => n.action === "reset"), null);
});

test("adding a glass counts and stores it", async () => {
  const ext = await loadExtension();
  await ext.action("add");
  await ext.action("add");
  assert.equal(ext.view.compact?.trailing?.value, "2/8");
  assert.deepEqual(ext.storage.today, { date: todayKey(), count: 2 });
  assert.ok(ext.find("button", (n) => n.action === "reset"));
});

test("undo never goes below zero", async () => {
  const ext = await loadExtension();
  await ext.action("remove");
  assert.equal(ext.view.compact?.trailing?.value, "0/8");
});

test("reaching the goal shows a success badge", async () => {
  const ext = await loadExtension({ settings: { goal: 2 }, storage: { today: { date: todayKey(), count: 1 } } });
  await ext.action("add");
  assert.ok(ext.texts().includes("Goal reached"));
  assert.equal(ext.find("ring")?.tone, "success");
});

test("a count from an earlier day starts over", async () => {
  const ext = await loadExtension({ storage: { today: { date: "2000-01-01", count: 6 } } });
  assert.equal(ext.view.compact?.trailing?.value, "0/8");
});

test("the goal and the compact style follow settings", async () => {
  const ext = await loadExtension({ storage: { today: { date: todayKey(), count: 3 } } });
  await ext.setSettings({ goal: 6, showProgress: true });
  assert.ok(ext.texts().includes("3 of 6 glasses"));
  assert.equal(ext.view.compact?.trailing?.type, "ring");
  assert.equal(ext.view.compact?.trailing?.value, 50);
});

test("reset clears today's count", async () => {
  const ext = await loadExtension({ storage: { today: { date: todayKey(), count: 5 } } });
  await ext.action("reset");
  assert.equal(ext.view.compact?.trailing?.value, "0/8");
});

test("commands from the terminal or Shortcuts add and reset", async () => {
  const ext = await loadExtension();
  await ext.command("add", 3);
  await ext.settle();
  assert.equal(ext.view.compact?.trailing?.value, "3/8");
  await ext.command("reset");
  await ext.settle();
  assert.equal(ext.view.compact?.trailing?.value, "0/8");
});

test("asks for no permissions and makes no requests", async () => {
  const ext = await loadExtension({ permissions: [] });
  await ext.action("add");
  assert.equal(ext.requests.length, 0);
  assert.equal(ext.errors.length, 0);
});
```
