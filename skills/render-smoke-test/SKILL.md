---
name: render-smoke-test
description: "MUST be used to prove a Flows app bundle actually renders (no white page) and to decide how strictly a dependency/toolchain bump must be checked. Runs the shipped deploy bundle in headless Chromium under the App Hosting path prefix and fails on empty #root, dev-shell index.html, 404 chunks, or boot errors. Triggers: white page, white screen, blank page, renders, smoke test, bundle check, package bump, dependency bump, upgrade vite, upgrade react."
allowed-tools: Read, Glob, Grep, Bash, Write
metadata:
  argument-hint: "[path to .cognite-bundles/*.zip or an unpacked bundle dir, default: newest zip]"
---

# Render smoke test (shared)

Proves the **shipped bundle** boots. This is the shared definition used by `dependencies-audit` (builder side), `flows-review-checks` (reviewer side) and `flows-external-app-submit`. Do not copy these checks into another skill.

Why it exists: an app shipped a Vite dev `index.html` (`/src/main.tsx`, `@vite/client`). The page loaded, the entry module never ran, `#root` stayed empty and the user saw a white page. No unit test, coverage number or package audit notices that.

## Step 1 — Decide whether this change is a "risky bump"

Compare `package.json` against the last reviewed commit (the SHA under `### Reviewed commit` in the latest `code-review-report.md`), or `origin/main` if there is no earlier review:

```bash
base=$(git log -1 --format=%H origin/main 2>/dev/null)   # or the last reviewed SHA
git diff "$base" -- package.json vite.config.* 
```

It is a **risky bump** (`RISKY=yes`) if any of these changed:

- any entry in `dependencies` (version or added/removed). Lockfile-only transitive churn does not count.
- a **major** version in `devDependencies`
- `vite`, `@vitejs/*`, `react`, `react-dom`, `typescript`, any `@cognite/*` package, or any bundler plugin, at any version
- `vite.config.*` (`base`, `build`, `plugins`)

Patch/minor bumps of lint, type or test-only devDependencies do **not** trigger. Otherwise `RISKY=no`.

## Step 2 — Run the bundle check (always)

Run it from the **app root** (the script resolves Playwright and `.cognite-bundles/` from the current directory). `check.mjs` sits next to this `SKILL.md`; skills are installed under the agent's skills directory (for example `.claude/skills/render-smoke-test/`), so use the path of this skill's directory, not `skills/…`:

```bash
node <this-skill-dir>/check.mjs [bundle.zip|dir]
```

Needs Playwright with Chromium in the app (`npm i -D playwright` and `npx playwright install chromium`; a patch/minor devDependency, does not trigger Step 1). Without it the script exits with that instruction.

The Dune CLI (`apps build`/`apps deploy`) already rejects a dev-shell `index.html`, missing assets and root-relative script/stylesheet paths while packaging. This check is the second layer: it proves the bundle actually boots in a browser.

The script unpacks the bundle (default: newest `.cognite-bundles/*.zip`), serves it under `/api/v1/projects/p/apphosting/apps/a/versions/1.0.0/assets/` (the App Hosting shape, so a wrong `base` or doubled `assets/assets` 404s), opens it in headless Chromium **inside a cross-origin iframe** (as Fusion does; `@cognite/app-sdk` throws "Custom app is not running in an iframe" when the bundle is opened bare), waits for `load` plus 3 s, and fails when:

| Check | Result |
| ----- | ------ |
| `index.html` references `/src/`, `@vite/client`, `localhost:` or `/@react-refresh` | **FAIL (dev shell)** |
| `#root` (or `#app`) has no child elements after the wait | **FAIL (white page)** |
| any same-origin request fails or is not 2xx/3xx | **FAIL (missing chunk / bad base)** |
| uncaught exception or `unhandledrejection` before the wait ends | **FAIL (boot error)** |

It writes `render-proof/screenshot.png` and `render-proof/result.json` and exits non-zero on failure.

**Host handshake.** The host page does not answer `READY_FOR_HANDSHAKE`, so a healthy app shows its own "Loading project…" UI. That is a child of `#root`, so it passes. A truly empty `#root` fails. An app stuck on that loading state forever also passes (not covered).

**Not covered.** Environment network failures such as `ERR_HTTP2_PROTOCOL_ERROR` on a chunk. Those are the host's missing-handshake timeout, not an app check.

## Output block (paste into `review-packages.md` and the code review report)

```markdown
### Render proof

- Risky bump: yes | no — <what changed>
- Bundle check: PASS | FAIL — <failing check>  (bundle: <file>, commit: <sha>)
- Screenshot: render-proof/screenshot.png
```

## Severity (used by `flows-review-checks`)

- Dev-shell `index.html`, empty `#root`, or a failing bundle check: **Must Fix** (1.1 scores 1–2)
- `RISKY=yes` and no passing bundle check: **Must Fix**
- `RISKY=no` and the bundle check was never run: **Should Fix**

## Test instructions (reproduce pass and fail on a fresh app)

```bash
npx @cognite/cli@latest apps create demo --display-name Demo --description Demo \
  --org cog-atlas --project atlas-greenfield --cluster greenfield \
  --base-url https://greenfield.cognitedata.com --no-spec-kit
cd demo && npm install && npm i -D playwright && npx playwright install chromium
npm run build
CHECK=<this-skill-dir>/check.mjs   # path of check.mjs next to this SKILL.md
```

| # | Setup | Command | Expected |
| - | ----- | ------- | -------- |
| 1 | good build | `node $CHECK dist` | PASS, screenshot shows "Loading project…" |
| 2 | dev shell | `mkdir dev && cp index.html dev/ && node $CHECK dev` | FAIL: dev shell, `/src/main.tsx` 404, white page |
| 3 | wrong base | `npx vite build --base=/ --outDir dist-base && node $CHECK dist-base` | FAIL: `/assets/*.js` and `.css` 404, white page |
| 4 | bad bump | `npm i react@19 --force && npx vite build --outDir dist-bump && node $CHECK dist-bump` | FAIL: boot error `ReactCurrentBatchConfig`, white page (only `react` bumped, `react-dom` stays 18) |

Restore `package.json` and the lockfile after case 4.
