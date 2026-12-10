# Notes to reviewer – Lightfox

Paste the section below into "Notes to Reviewer" when uploading a version.
Check the axe-core version and hash again after dependency updates
(`node -p "require('axe-core/package.json').version"`, `sha256sum node_modules/axe-core/axe.min.js`).

---

**Build from source**

The uploaded package is built from the attached source archive with esbuild (bundled + minified).

- Tested on: Windows 11, Node.js 26.14, npm 11.21 (any OS with Node.js ≥ 20.19 works)
- Commands, run in the root of the source archive:
  1. `npm ci`
  2. `npm run build -- --clean`
- Output: `dist/` (exactly the content of the uploaded package). `scripts/build.mjs` copies
  `public/` (manifest, locales, popup HTML/CSS, icons), copies `node_modules/axe-core/axe.min.js`
  unchanged, and bundles `src/background/main.ts` → `background.js`, `src/content/main.ts` →
  `content.js`, `src/popup/main.ts` → `popup.js`.

**Third-party code**

- `axe.min.js`: axe-core 4.14.0, unmodified copy of `axe.min.js` from the npm package
  (https://github.com/dequelabs/axe-core, MPL-2.0),
  SHA-256 `20c09fe157a8a34a30e241aaa1fcdade657734f08ab379ecfbeb7d45cc46e878`.
  The `DANGEROUS_EVAL` / `UNSAFE_VAR_ASSIGNMENT` lint warnings all come from this file (axe's
  template compiler for custom locales). Lightfox never calls `axe.configure()` with a locale,
  so that code path is not used.
- `web-vitals` 6.2.3 (https://github.com/GoogleChrome/web-vitals, Apache-2.0), bundled into
  `content.js` from the npm package.

**Permissions**

- `activeTab` + `scripting` + host permission `<all_urls>`: an audit (started by the user from
  the popup) reloads the tab without cache and then injects `content.js` and `axe.min.js` to
  measure that fresh load. The `activeTab` grant does not survive the reload, so the host
  permission is needed to inject after it. Nothing is injected outside of an audit; there are
  no static content scripts.

**Data:** no network requests of its own, no remote code, no data collection
(`data_collection_permissions: none`). Results stay in memory (5 min cache) or are exported as
JSON only on user request.

**How to test**

1. Open any https page, e.g. https://developer.mozilla.org/
2. Click the toolbar button: the page reloads, after a few seconds the popup shows the scores
3. Expand a category to see the findings; "Export JSON" downloads the report
