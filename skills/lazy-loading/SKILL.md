---
name: lazy-loading
description: "MUST be used when adding a page or route to a Flows app, adding a heavy library (charts, tables, PDF, maps, 3D), or touching vite.config.ts build options. Keeps every non-landing page behind React.lazy, heavy libraries out of the startup bundle, and the build config close to the template default. Triggers: lazy loading, React.lazy, Suspense, code splitting, dynamic import, import(), manualChunks, vendor chunk, startup bundle, initial bundle size, chunk, modulePreload, inlineDynamicImports, KaTeX fonts."
allowed-tools: Read, Glob, Grep, Edit, Write, Shell
metadata:
  argument-hint: "[page, route file, or vite.config.ts — e.g. 'src/App.tsx']"
---

# Lazy Loading in Flows Apps

Keep the code the app needs before its first render small, and load everything else when the user opens it. Apply to **$ARGUMENTS**, or to the whole app if no argument is given.

The split comes from **app code** (`React.lazy` + `import()`), not from build config. The template's default `vite.config.ts` already puts each `import()` in its own file and leaves it out of `index.html`. Most mistakes here come from build options that undo that.

## Why

These numbers come from one Flows app (React 18, Vite 7, Aura, `@cognite/app-sdk`) with a landing page and two heavier pages: Charts (echarts) and Table (`@tanstack/react-table`, 5,000 rows). Sizes are gzip, measured from builds. Load times were not measured.

| Variant | Startup JS | Loaded later |
|---|---|---|
| No lazy loading | 571 KB, 1 file | none |
| Vendor chunk, no lazy loading | 569 KB, 2 files | none |
| Lazy loading + vendor chunk | 176 KB, 2 files | 394 KB, 2 files |
| **Lazy loading, default Vite config** | **176 KB, 1 file** | 394 KB, 2 files |
| Lazy loading, lazy pages merged into one file | 176 KB, 1 file | 394 KB, 1 file |

Lazy-loading the two heavy pages cut startup JS by about 70%. The browser downloads, parses and runs less code before the first page renders and the app connects to the host, and users who never open those pages never pay for them. The vendor chunk saved no bytes and added a startup request.

## Rules

1. **Lazy-load every page except the landing page.**
2. **Leave `vite.config.ts` at the template default** for chunking. No `manualChunks`, no vendor chunk.
3. **Keep heavy libraries behind the lazy boundary.** Nothing the landing page imports, directly or through a shared helper, may import them.
4. **Don't lazy-load what the landing page needs**, and keep `connectToHostApp` in the startup code.
5. **Verify with a build**, not by reading code. See [Verify](#verify).

## Step 1 — Lazy-load pages

Find the router (usually `src/App.tsx` or `src/routes.tsx`) and every page it imports statically.

```bash
grep -rn --include="*.tsx" --include="*.ts" -E "^import .* from ['\"].*/pages/" src/
```

Convert each page except the landing page to `React.lazy` and wrap the routes in one `Suspense`:

```tsx
// BAD — every page is in the startup file
import { HomePage } from "./pages/HomePage";
import { ChartsPage } from "./pages/ChartsPage";
import { TablePage } from "./pages/TablePage";

// GOOD — only the landing page is in the startup file
import { lazy, Suspense } from "react";
import { HomePage } from "./pages/HomePage";

const ChartsPage = lazy(() =>
  import("./pages/ChartsPage").then((m) => ({ default: m.ChartsPage }))
);
const TablePage = lazy(() =>
  import("./pages/TablePage").then((m) => ({ default: m.TablePage }))
);

<Suspense fallback={<PageLoader />}>
  <Routes>
    <Route path="/" element={<HomePage />} />
    <Route path="/charts" element={<ChartsPage />} />
    <Route path="/table" element={<TablePage />} />
  </Routes>
</Suspense>
```

- Use `.then((m) => ({ default: m.X }))` for named exports. Don't add default exports just for `lazy`.
- Use an Aura loader or skeleton for the fallback so the shell keeps its layout while the page loads.
- Put the lazy routes inside an error boundary with a reload action. A user with the app open during a redeploy can request a chunk file that no longer exists.
- If the app uses a React Router data router, the route-level `lazy` property works the same way.
- The same applies to heavy components inside the landing page that aren't visible on first render (a chart in a closed panel, a PDF viewer in a dialog): lazy-load the component, not just the page.

## Step 2 — Keep heavy libraries behind the boundary

A lazy page only stays out of startup if **nothing the startup code imports** references it or its libraries. One static import from a shared helper pulls a whole library back into the startup file, and nothing visible changes.

```bash
# Heavy libraries imported outside the page folders
grep -rln --include="*.ts" --include="*.tsx" -E "from ['\"](echarts|zrender|recharts|@tanstack/react-table|pdfjs-dist|three|@cognite/reveal)" src/ | grep -v "/pages/"
```

For each hit, check whether the landing page or `main.tsx` can reach that file. If so, move the import into the page folder or a component only lazy pages use.

```ts
// BAD — src/utils/format.ts, imported by HomePage AND ChartsPage
import * as echarts from "echarts";
export const formatDate = (d: Date) => d.toISOString();
export const initChart = (el: HTMLElement) => echarts.init(el);

// GOOD — split it: shared code has no heavy imports
// src/utils/format.ts
export const formatDate = (d: Date) => d.toISOString();
// src/pages/charts/initChart.ts  (only ChartsPage imports this)
import * as echarts from "echarts";
export const initChart = (el: HTMLElement) => echarts.init(el);
```

**Aura wraps heavy libraries.** Aura's chart wraps `recharts` and its data grid wraps `@tanstack/react-table`. Importing those Aura components from the landing page pulls those libraries into startup. Import them only from lazy pages.

## Step 3 — Keep startup code in startup

Don't lazy-load:

- The landing page and anything it renders on first paint. Lazy-loading it adds a round trip before the first render.
- React, `@cognite/app-sdk`, Aura core components and styles used by the landing page.
- The `connectToHostApp` call and the auth/provider setup around it. Moving it behind `import()` changes when the app reports itself ready to the host. See [setup-flows-auth](../setup-flows-auth/SKILL.md) and [handle-startup-state](../handle-startup-state/SKILL.md).

## Step 4 — Keep the build config default

Search `vite.config.ts` for options that work against the split:

```bash
grep -n -E "manualChunks|inlineDynamicImports|modulePreload|advancedChunks|codeSplitting" vite.config.*
```

| Option | Problem | Fix |
|---|---|---|
| `manualChunks` vendor rule (react, react-dom, Aura, Cognite SDK) | Saved 2 KB of 571 KB and added a second startup file. Every startup file is one more request before the app can run. The caching argument is weak when the app revalidates its files on every load. | Remove it. |
| Package-based `manualChunks` rule that includes `@cognite/aura` | Also pulls `recharts` and `@tanstack/react-table` into a startup chunk, even if only lazy pages use them. A hidden way to lose lazy loading. | Remove it. Avoid package-based chunk rules altogether. |
| `inlineDynamicImports: true` | Puts everything in one file. Undoes every `import()`. | Remove it. |
| `build.modulePreload: false` | Removes no files. The browser only discovers startup files later. | Remove it. |

## Optional tuning

Only after Steps 1–4 pass and you've verified the build.

**Merge lazy pages into one file** (small apps with a few lazy pages). A `manualChunks` rule based on the import graph, not on package names, gives exactly one startup file and one deferred file. Name **both** chunks: if only the lazy one is named, Rollup can move shared startup code such as React into the deferred file.

```ts
// vite.config.ts — Rollup-based Vite (7 and earlier)
import type { GetModuleInfo } from "rollup";

const startupCache = new Map<string, boolean>();

// `importers` holds static importers only, so modules reached only via import() are not startup.
function reachesEntry(id: string, getModuleInfo: GetModuleInfo, seen: Set<string>): boolean {
  if (startupCache.has(id)) return startupCache.get(id)!;
  if (seen.has(id)) return false;
  seen.add(id);
  const info = getModuleInfo(id);
  if (!info) return false;
  return info.isEntry || info.importers.some((i) => reachesEntry(i, getModuleInfo, seen));
}

function isStartup(id: string, getModuleInfo: GetModuleInfo): boolean {
  if (!startupCache.has(id)) startupCache.set(id, reachesEntry(id, getModuleInfo, new Set()));
  return startupCache.get(id)!;
}

export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks(id, { getModuleInfo }) {
          return isStartup(id, getModuleInfo) ? "index" : "lazy";
        },
      },
    },
  },
});
```

Trade-off: opening any lazy page downloads all of them. Per-page files (the default) are better for larger apps.

**`build.target: "es2022"`** saved about 5 KB (less down-levelled syntax). Confirm every supported browser handles ES2022 first.

**Drop KaTeX fonts.** Aura's stylesheet imports KaTeX's CSS for its math component, which adds 59 font files (about 1 MB) to every build. Removing the KaTeX `@font-face` rules cut the measured build from 3.06 MB to 1.98 MB and startup CSS from 38.7 to 33.6 KB. Load time barely changes, since browsers never download fonts the page doesn't use. **Skip this if the app renders maths.**

Strip the rules from the built CSS and delete the font files they referenced. Removing the rules earlier (for example with a PostCSS plugin) is not enough, because Vite has already emitted the font files by then.

```ts
// vite.config.ts
import type { Plugin } from "vite";

function dropKatexFonts(): Plugin {
  return {
    name: "drop-katex-fonts",
    apply: "build",
    enforce: "post",
    generateBundle(_, bundle) {
      for (const [fileName, file] of Object.entries(bundle)) {
        if (/KaTeX_[^/]*\.(woff2?|ttf)$/.test(fileName)) {
          delete bundle[fileName];
        } else if (file.type === "asset" && fileName.endsWith(".css")) {
          file.source = String(file.source).replace(/@font-face\s*\{[^}]*KaTeX[^}]*\}/g, "");
        }
      }
    },
  };
}
// plugins: [react(), dropKatexFonts()]
```

Check with `ls dist/assets | grep -c KaTeX` (should print `0`) and `grep -c KaTeX_ dist/assets/*.css` (should print `0` for every file).

## Verify

### 1. Read the build output

```bash
npm run build
# Startup files: what index.html loads up front
grep -oE '(src|href)="[^"]+\.(js|css)"' dist/index.html
# All JS files with gzip size
for f in dist/assets/*.js; do printf "%8d  %s\n" "$(gzip -c "$f" | wc -c)" "$f"; done | sort -n
```

The startup files are the ones `dist/index.html` references with `<script>` or `<link rel="modulepreload">`. Each lazy page should appear as a separate `assets/*.js` file that `index.html` does **not** reference. Expect one startup JS file with the default config.

### 2. Add a build test

This is the check that matters most: it catches heavy libraries that reach startup through another file, which code review and lint miss. Write a small report from the build, then assert on it.

```ts
// vite.config.ts
import { writeFileSync } from "node:fs";
import type { Plugin } from "vite";

function bundleReport(): Plugin {
  return {
    name: "bundle-report",
    apply: "build",
    generateBundle(_, bundle) {
      const chunks = Object.values(bundle)
        .filter((c) => c.type === "chunk")
        .map((c) => ({ fileName: c.fileName, modules: c.moduleIds }));
      writeFileSync("bundle-report.json", JSON.stringify(chunks, null, 2));
    },
  };
}
// plugins: [react(), bundleReport()]
```

```ts
// bundle-report.test.ts — run after `vite build`
import { readFileSync } from "node:fs";
import { gzipSync } from "node:zlib";
import { describe, expect, it } from "vitest";

const BUDGET_KB = 250;
const HEAVY = /node_modules\/(echarts|zrender|recharts|@tanstack\/react-table)\//;

const html = readFileSync("dist/index.html", "utf8");
const startupFiles = [...html.matchAll(/(?:src|href)="\/?([^"]+\.js)"/g)].map((m) => m[1]);
const report: { fileName: string; modules: string[] }[] = JSON.parse(
  readFileSync("bundle-report.json", "utf8")
);
const startupChunks = report.filter((c) => startupFiles.includes(c.fileName));

describe("startup bundle", () => {
  it("has no heavy libraries", () => {
    const leaked = startupChunks.flatMap((c) => c.modules.filter((m) => HEAVY.test(m)));
    expect(leaked).toEqual([]);
  });

  it(`stays under ${BUDGET_KB} KB gzip`, () => {
    const bytes = startupFiles.reduce(
      (sum, f) => sum + gzipSync(readFileSync(`dist/${f}`)).length,
      0
    );
    expect(bytes / 1024).toBeLessThan(BUDGET_KB);
  });
});
```

Add `bundle-report.json` to `.gitignore`, and a script such as `"test:bundle": "vite build && vitest run bundle-report.test.ts"`. Adjust `HEAVY` to the libraries the app actually uses, and the path prefix in `startupFiles` if the app sets a Vite `base`.

### 3. Optional: lint rule

`@typescript-eslint/no-restricted-imports` can ban static imports of page modules and heavy libraries outside the page folders. It only checks static `import`, so `import()` stays allowed. It catches direct mistakes but not imports that arrive through another file, which is why the build test matters more.

```js
// eslint.config.js
{
  files: ["src/**/*.{ts,tsx}"],
  ignores: ["src/pages/**"],
  rules: {
    "@typescript-eslint/no-restricted-imports": ["error", {
      patterns: [
        { group: ["**/pages/**", "!**/pages/HomePage*"], message: "Lazy-load pages with React.lazy(() => import(...))." },
        { group: ["echarts", "echarts/*", "recharts", "@tanstack/react-table"], message: "Heavy library: import it only from a lazy page." },
      ],
    }],
  },
}
```

## Done

Report:

- Startup JS (gzip, file count) before and after, from the build output. Don't estimate.
- Which pages are lazy and which stay in startup, and why.
- Any `vite.config.ts` options removed or added.
- Whether the build test and lint rule were added.

For broader performance work (re-renders, queries, virtualization), use the [performance](../performance/SKILL.md) skill.
