# Bundling and lazy loading: tuning and verification

Detail for Step 8 of the [performance](../SKILL.md) skill. Read Step 8 first.

## Optional tuning

Only after Step 8 passes and you've verified the build.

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

## Build test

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

## Optional: lint rule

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
