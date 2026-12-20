---
name: review-adanotch-extension
description: >
  This skill should be used when the user wants an existing Adanotch extension checked, fixed up or shipped: "review
  my Adanotch extension", "eklentimi incele", "is this extension ready to publish", "why does adanotch lint warn",
  "my extension gets stopped", "package as .adanotchext", "adanotch build", "yayına hazırla",
  "/review-adanotch-extension". It audits manifest, permissions, view, runtime limits, compatibility, privacy and
  tests, fixes what the user approves, and produces the `.adanotchext` package.
metadata:
  version: "0.1.1"
---

# Review and package an Adanotch extension

Load the `adanotch-extension-api` skill first; judge everything against it. Reply in the user's language.

## 1. Read the project

Read `manifest.json`, `package.json`, both `tsconfig.json` files and every file under `src/` and `test/`. Note the
`@adanotch/kit` version in `package.json`; if it is newer than 0.4.x, say the API reference may be behind.

When the dependencies are already installed (`node_modules` exists) and a shell is available, run the project's own
scripts and keep the output for the report:

```sh
npm run typecheck
npm test
npm run build
```

Do not install packages or tools to make these run. When they can't run, list them for the user to run, together
with `npm run lint` (Adanotch's own check), and ask for the output.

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
- re-run typecheck, tests and build when they could run before, and report the new results

## 4. Prepare the release

When there are no blockers left and the user wants to ship:

1. Bump `version` in `manifest.json` (and `package.json`); ask which part (patch / minor / major) when unclear.
2. Tell the user to run `npm run package`, which builds and writes `<name>-<version>.adanotchext` containing only
   `manifest.json`, the `main` bundle, the icon image and `signature`.
3. List what to check by hand in Adanotch after they install it there themselves: compact fits beside the notch,
   card layout, the permission prompt text, error states.

Building, installing and sharing the package are the user's steps; never publish, upload or push anything.
