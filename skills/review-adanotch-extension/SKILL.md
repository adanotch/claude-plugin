---
name: review-adanotch-extension
description: >
  This skill should be used when the user wants an existing Adanotch extension checked, fixed up or shipped: "review
  my Adanotch extension", "eklentimi incele", "is this extension ready to publish", "why does adanotch lint warn",
  "my extension gets stopped", "package as .adanotchext", "adanotch build", "yayına hazırla",
  "/review-adanotch-extension". It audits manifest, permissions, view, runtime limits, compatibility, privacy and
  tests, fixes what the user approves, and produces the `.adanotchext` package.
metadata:
  version: "0.1.0"
---

# Review and package an Adanotch extension

Load the `adanotch-extension-api` skill first; judge everything against it. Reply in the user's language.

## 1. Read the project

Read `manifest.json`, `package.json`, both `tsconfig.json` files, every file under `src/` and `test/`, and, when present,
`node_modules/@adanotch/kit/package.json` (installed kit version) and its `CHANGELOG.md`.

Run what is available, in this order, and keep the output for the report:

```sh
npm run typecheck   # or: npx tsc --noEmit && npx tsc --noEmit -p test
npm test
npm run build
adanotch lint .     # the Adanotch app's CLI; skip with a note when it isn't on PATH
```

## 2. Check

Go through `references/checklist.md` section by section. For each finding record: severity (**blocker** = Adanotch
refuses it, it crashes or gets stopped, or it leaks data; **should fix** = wrong behaviour, missing permission
handling, untested path; **nit** = style), file and line, what goes wrong for the user, and the concrete fix.

Do not report a finding without having seen the code that causes it. Do not suggest APIs that the kit does not have.

## 3. Report

Lead with a one-line verdict: ready to ship / ready after N fixes / not ready. Then the findings, blockers first, as a
short list. Then the command results (typecheck, tests, build, lint) in one line each.

Ask before changing files, unless the user already asked for fixes. When fixing:

- keep each fix minimal and in the project's style
- add or update a test for every behaviour fix
- re-run typecheck, tests, build and lint, and report the new results

## 4. Package

When there are no blockers left and the user wants a package:

1. Bump `version` in `manifest.json` (and `package.json`) if the user is shipping a new release; ask which part
   (patch / minor / major) when unclear.
2. `npm run build` then `adanotch build . [--out <file>]` → `<name>-<version>.adanotchext` containing only
   `manifest.json`, the `main` bundle, the icon image and `signature`.
3. Tell the user how to try it: Settings › Extensions › Install extension…, and what to check by hand (compact fits
   beside the notch, card layout, permission prompt text, error state offline).

Never publish, upload or push anything without the user's explicit go-ahead.
