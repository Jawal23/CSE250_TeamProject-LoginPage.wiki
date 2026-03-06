# ES Modules & Vite

ES Modules are JavaScript's native module system. Vite is a build tool built entirely around them — serving your source files as-is during development, and bundling them optimally for production.

---

## Table of Contents

1. [Why Modules Exist](#1-why-modules-exist)
2. [ES Modules — The Syntax](#2-es-modules--the-syntax)
3. [How Browsers Load ES Modules](#3-how-browsers-load-es-modules)
4. [ESM vs CommonJS](#4-esm-vs-commonjs)
5. [What is Vite?](#5-what-is-vite)
6. [How Vite Uses ES Modules](#6-how-vite-uses-es-modules)
7. [Production Builds](#7-production-builds)
8. [Getting Started with Vite](#8-getting-started-with-vite)

---


ES Modules (ESM) are the only module system built into JavaScript itself. Everything else was a workaround.

---

## 1. ES Modules — The Syntax

### Exporting

```js
// Named exports — a module can have many
export const PI = 3.14159;
export function add(a, b) { return a + b; }

// Default export — only one per module, for the "main" thing
export default class Logger { ... }
```

### Importing

```js
// Named import — name must match exactly (or use an alias)
import { add, PI } from './math.js';
import { add as sum } from './math.js';   // alias

// Default import — you choose the name
import Logger from './Logger.js';

// Entire module as a namespace object
import * as MathUtils from './math.js';
MathUtils.add(2, 3); // 5
```

### Dynamic Import — Load on Demand

`import()` is a function that returns a Promise. Use it to load code only when it's actually needed.

```js
// Only loads the chart library when the user opens the chart view
async function showChart() {
  const { Chart } = await import('./Chart.js');
  new Chart(document.getElementById('canvas'));
}
```

> This is the foundation of **code splitting** — shipping less JavaScript on the initial page load.

### Barrel Files — Clean Public APIs

A barrel file re-exports from multiple modules so consumers have one clean import path.

```js
// utils/index.js
export { add, multiply } from './math.js';
export { formatDate }    from './dates.js';
export { fetchUser }     from './api.js';

// Consumer
import { add, fetchUser } from './utils';  // one import, not three
```

---

## 2. How Browsers Load ES Modules

Add `type="module"` to your script tag — that's all the browser needs.

```html
<script type="module" src="./main.js"></script>
```

The browser then processes modules in three phases:

1. **Construction** — Parses each file, reads `import` statements, and recursively fetches every dependency. This builds the full module graph.
2. **Instantiation** — Allocates memory for all exports. Exports are **live bindings** (references, not copies) — if a value changes, all importers see it immediately.
3. **Evaluation** — Runs the module code. Each module executes **exactly once**, no matter how many times it is imported.

Two important behaviours that come free with `type="module"`:
- Scripts are **deferred by default** (run after HTML is parsed)
- Each module has its own **strict-mode scope** — no global leakage

---

## 3. ESM vs CommonJS

| | ES Modules | CommonJS |
|---|---|---|
| **Syntax** | `import` / `export` | `require()` / `module.exports` |
| **Standard** | JavaScript language spec | Node.js convention |
| **Browser native** | ✅ Yes | ❌ No |
| **Loading** | Asynchronous | Synchronous |
| **Analysable at build time** | ✅ Yes — static | ❌ No — dynamic |
| **Tree-shakeable** | ✅ Yes | ❌ No |
| **Top-level `await`** | ✅ Yes | ❌ No |

**Why "static" matters:** Because `import` statements are always at the top level and never inside `if` blocks or functions, a build tool can read your entire import graph *before running any code*. This is what makes tree-shaking and instant HMR possible.

---

## 4. What is Vite?

Vite is a frontend build tool that uses native ES Modules as its core architecture. It was created by Evan You (creator of Vue) and released in 2020.

**The problem it solves:** webpack processes and bundles *every file in your project* before the dev server can start. For large apps, this means 30–60 second startup times and slow HMR.

Vite's answer: **don't bundle during development at all.**

```
webpack dev server:   all files → bundle everything → serve one big file
Vite dev server:      serve files individually as native ES Modules, transform on demand
```

The result: Vite's dev server starts in **< 300ms** regardless of how large your project is.

---

## 5. How Vite Uses ES Modules

### Development: No Bundling

When you run `npm run dev`, Vite splits your code into two categories:

**Dependencies** (`node_modules`):
- Pre-bundled *once* using [esbuild](https://esbuild.github.io/) (written in Go, 10–100× faster than webpack)
- CommonJS packages are converted to ESM so the browser can load them
- Cached in `node_modules/.vite` — subsequent restarts are instant

**Your source files** (`src/`):
- Served individually as native ES Modules — **no bundling**
- Transformed *on demand* when the browser requests them (TypeScript → JS, JSX → JS, etc.)
- The browser's own module loader drives the entire process

```
Browser requests index.html
  → Vite serves it with <script type="module" src="/src/main.tsx">
  → Browser requests /src/main.tsx
  → Vite transforms TSX → returns ESM
  → Browser reads imports, requests /src/App.tsx, /src/index.css ...
  → Vite transforms each file on demand
```

### Hot Module Replacement (HMR)

When you edit a file, Vite only re-transforms *that one file*. Because ESM imports are static, Vite knows the exact dependency graph and sends a targeted update via WebSocket.

- **webpack HMR:** walks the full module graph, recompiles affected chunks — slows down as the app grows
- **Vite HMR:** re-transforms one file, updates the browser — stays fast regardless of app size

> HMR in Vite typically completes in **< 50ms**.

### Tree-Shaking

Because ESM is statically analysable, Vite's production builder (Rollup) can determine at build time exactly which exports are used. Unused code is simply removed.

```js
// utils.js
export function used()         { ... }  // ✅ kept
export function neverImported() { ... }  // ❌ removed from bundle
```

This is impossible with CommonJS — `require()` is a runtime function call that can't be analysed ahead of time.

### Code Splitting

Dynamic `import()` in your source code becomes an automatic split point in the production build. The chunk is only downloaded when the user actually needs it.

```js
// Vite creates a separate JS chunk for this route automatically
const Dashboard = React.lazy(() => import('./pages/Dashboard'));
```

---

## 6. Production Builds

Despite the no-bundle dev server, Vite **does bundle for production** using [Rollup](https://rollupjs.org/). This is intentional — serving hundreds of individual module files in production creates HTTP waterfall request chains that hurt performance.

```
npm run build  →  dist/
├── index.html
├── assets/index-D3b8f2a1.js     # main bundle (content-hashed)
├── assets/vendor-Cb4e91f2.js    # dependencies chunk
├── assets/Dashboard-Fa2d3b1c.js # lazy-loaded route chunk
└── assets/index-B7c3a921.css    # extracted CSS
```

**What Rollup does:**
- Tree-shakes all unused exports
- Creates separate chunks for each `import()` boundary
- Minifies output using esbuild
- Generates content-hashed filenames for long-term browser caching

> **Development:** Native ESM, no bundling, instant startup
> **Production:** Rollup-bundled, tree-shaken, code-split, minified

---

## 7. Getting Started with Vite

### Create a Project

```bash
npm create vite@latest my-app
# Choose framework: React / Vue / Svelte / Vanilla / etc.
# Choose variant: JavaScript / TypeScript

cd my-app && npm install && npm run dev
```

### Project Structure

```
my-app/
├── index.html          ← entry point (not in /public — Vite processes it directly)
├── public/             ← static assets served as-is
├── src/
│   ├── main.tsx        ← JS entry point
│   └── App.tsx
├── vite.config.ts      ← Vite configuration
└── package.json
```

### Key Config Options

```ts
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react-swc';

export default defineConfig({
  plugins: [react()],

  resolve: {
    alias: { '@': '/src' }  // import '@/components/Button' instead of '../../..'
  },

  server: {
    port: 3000,
    proxy: { '/api': 'http://localhost:8080' }  // forward API calls
  }
});
```

### Environment Variables

Prefix with `VITE_` to expose a variable to client code.

```bash
# .env
VITE_API_URL=http://localhost:8080
```

```js
// In your code
const url = import.meta.env.VITE_API_URL;
```

> `import.meta` is an ES Module-only object. Vite extends it with `import.meta.env` (env vars) and `import.meta.hot` (HMR API).

---

## Summary

```
ES Modules  →  static imports/exports built into the JS language
                ↓
Vite dev    →  serves your ESM source files directly to the browser
               no bundling → instant startup, fast HMR
                ↓
Vite build  →  Rollup bundles + tree-shakes your ESM for production
               smaller bundles, code splitting, long-term caching
```

Every performance advantage Vite has over webpack flows from one decision: treat ES Modules as a first-class primitive rather than something to be compiled away.
