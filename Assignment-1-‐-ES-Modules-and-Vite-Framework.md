# ES Modules & Vite

> **Sources:** [MDN Web Docs — JavaScript Modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules) · [Vite Official Docs — Why Vite](https://vite.dev/guide/why) · [Node.js ESM Docs](https://nodejs.org/api/esm.html)

---

## What is a Module?

Imagine you are writing an essay and instead of writing everything in one enormous document, you split it into sections — introduction, body, conclusion — each in its own file. You then combine them at the end. A **module** in JavaScript works the same way.

A module is simply **a JavaScript file that can share its code with other files, and use code from other files.** Instead of cramming all your code into one giant file, you split it into small, focused files. Each file handles one thing — a file for user authentication, a file for date formatting, a file for API calls, and so on.

Before modules existed in JavaScript, every file you loaded in a webpage shared the same global space. If two files both created a variable called `data`, they would silently overwrite each other, causing bugs that were very hard to track down. Modules solve this by giving each file its own isolated scope.

---

## What are ES Modules?

An **ES Module** is just a JavaScript file that can:
- **Export** things it defines (functions, variables, classes) so other files can use them
- **Import** things from other files

That's the core idea. Each file is treated as its own isolated module with its own scope. Nothing leaks out unless you explicitly export it, and you can't use something from another file unless you explicitly import it.

This is actually a much cleaner system than older approaches (we'll compare them shortly).

### Quick Analogy

Think of ES Modules like different departments in a company:
- The **Accounts department** (one module) handles financial calculations
- The **HR department** (another module) handles employee records
- If Marketing needs salary data, they formally request it from Accounts — they don't just walk in and grab files

ES Modules work the same way. Each module keeps its own data private by default, and only shares what it explicitly chooses to export.

---

## The Two Keywords: `export` and `import`

ES Modules work using just two keywords.

- `export` — marks what a file wants to share with the outside world
- `import` — brings in what another file has exported

### Exporting code

Say you have a file called `math.js` that contains some helper functions:

```js
// math.js

export function add(a, b) {
  return a + b;
}

export function multiply(a, b) {
  return a * b;
}
```

The `export` keyword in front of each function says: *"This function is available for other files to use."* Functions without `export` remain private to this file.

### Importing code

Now in another file, you can bring in exactly what you need:

```js
// app.js

import { add, multiply } from './math.js';

console.log(add(2, 3));       // 5
console.log(multiply(4, 5));  // 20
```

The curly braces `{ add, multiply }` let you pick exactly which pieces you want. You do not have to import everything — just what you need.

### Default exports

Sometimes a file has one main thing to share. For that, you use a **default export**:

```js
// greet.js

export default function greet(name) {
  return `Hello, ${name}!`;
}
```

Importing a default export looks slightly different — no curly braces, and you can name it whatever you like:

```js
// app.js

import greet from './greet.js';

console.log(greet('Alice'));  // Hello, Alice!
```

A file can have only **one** default export, but as many named exports as needed.

### Renaming imports

If two modules export something with the same name, you can rename on import to avoid a clash:

```js
import { add as addNumbers } from './math.js';
import { add as addStrings } from './strings.js';
```

---

## How Browsers Load ES Modules

To tell the browser you are using a module, add `type="module"` to your `<script>` tag in your HTML file:

```html
<script type="module" src="./app.js"></script>
```

That one attribute changes how the browser handles the file. According to [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules), scripts loaded as modules behave differently from regular scripts in a few important ways:

- **Deferred by default** — the script runs after the HTML has finished loading, so you do not need to worry about the script running before the page elements exist.
- **Own scope** — variables declared inside a module are not added to the global `window` object. This prevents naming conflicts between files.
- **Loaded once** — even if ten different files import the same module, the browser only downloads and runs it once. It caches the result.
- **Strict mode always on** — modules automatically run in strict mode, which prevents common JavaScript mistakes.

The browser reads your entry file, sees its `import` statements, fetches those files, then reads their `import` statements, and so on — building up a complete picture of everything your application needs before running anything.

---

## Dynamic Imports — Loading Code on Demand

Everything above uses **static imports**, which must sit at the top of your file and always load. But sometimes you only want to load code when it is actually needed — for example, only load a PDF export library when the user clicks "Export to PDF."

For this, JavaScript provides **dynamic import**, which works like a function and returns a Promise:

```js
// Only load the heavy library when the user needs it
async function exportPDF() {
  const { generatePDF } = await import('./pdf-library.js');
  generatePDF(document.body);
}
```

This is called **lazy loading** — the code is loaded lazily, only when needed, rather than upfront. It makes your initial page load faster because the browser is not downloading code it may never use.

---

## ES Modules vs CommonJS — What is the Difference?

You will encounter both systems in the JavaScript ecosystem, so it helps to know the difference.

**CommonJS** is the older system used in Node.js:

```js
// CommonJS (Node.js style)
const { add } = require('./math');   // importing
module.exports = { add };            // exporting
```

**ES Modules** is the modern standard:

```js
// ES Modules (modern standard)
import { add } from './math.js';     // importing
export function add(a, b) { ... }    // exporting
```

The key practical difference is that `require()` is a function that runs at runtime, so JavaScript cannot know ahead of time what it will load. `import` is a declaration that is read before any code runs, giving tools the ability to analyse your code structure upfront. This is what enables a feature called **tree-shaking** — automatically removing code that is imported but never used, making your final bundle smaller.

---

## What is Vite?

Now that you understand ES Modules, Vite makes a lot more sense.

Vite (French for "quick", pronounced *veet*) is a build tool that aims to provide a faster and leaner development experience for modern web projects. It was created by Evan You, the developer behind Vue.js.

Vite has two jobs:

1. **A development server** — runs on your machine while you are building your app, letting you see changes instantly
2. **A build command** — packages your code into optimised files ready for deployment on a real server

---

## The Problem Vite Solves

Before tools like Vite, developers used bundlers like webpack. A bundler reads all your JavaScript files, follows every `import` statement, and stitches everything together into one big file that the browser can load.

This works, but it has a cost. As the [official Vite docs explain](https://vite.dev/guide/why), as we build more and more ambitious applications, the amount of JavaScript we are dealing with is also increasing dramatically. It is not uncommon for large scale projects to contain thousands of modules. We are starting to hit a performance bottleneck for JavaScript based tooling: it can often take an unreasonably long wait (sometimes up to minutes!) to spin up a dev server, and even with Hot Module Replacement (HMR), file edits can take a couple of seconds to be reflected in the browser.

In plain terms: the bigger your project gets, the longer you wait for your dev server to start, and the longer you wait to see your code changes in the browser. That slow feedback hurts productivity.

---

## How Vite Uses ES Modules

Vite's solution is to not bundle your code at all during development. Instead, it exploits the fact that modern browsers now understand ES Modules natively.

Vite improves the dev server start time by first dividing the modules in an application into two categories: **dependencies** and **source code**.

**Dependencies** are the packages you install from npm — things like React, lodash, or date-fns. These rarely change. Vite pre-bundles dependencies using esbuild. esbuild is written in Go and pre-bundles dependencies 10–100x faster than JavaScript-based bundlers. This is done once and cached, so subsequent server starts are near-instant.

**Your source code** — the files you actually write — is a different story. Vite serves source code over native ESM. This is essentially letting the browser take over part of the job of a bundler: Vite only needs to transform and serve source code on demand, as the browser requests it.

What this means in practice:

- You run `npm run dev`
- Vite starts immediately — in under a second — because it has not processed anything yet
- The browser opens your app and requests `main.js`
- Vite transforms just that one file and sends it back
- The browser sees its `import` statements, requests those files
- Vite transforms each one on demand, as requested

The browser is doing the work of piecing modules together, using the native ES Module support it already has. Vite just sits in the middle, doing any necessary transformations (like converting TypeScript to JavaScript) file by file, only when asked.

---

## Hot Module Replacement (HMR)

Hot Module Replacement means that when you edit a file and save it, the browser updates *just that part of the page* without doing a full page reload. Your application keeps its current state — form inputs stay filled, your scroll position stays put.

As noted in the [Vite docs](https://vite.dev/guide/why), when a file is edited, Vite only needs to precisely invalidate the chain between the edited module and its closest HMR boundary, making HMR updates consistently fast regardless of the size of your application.

This is a direct benefit of how ES Modules work. Because every import relationship is explicitly declared, Vite knows exactly which parts of your app are affected by a change, and only updates those parts. With older bundler-based tools, HMR slows down as your app grows because more code needs to be reprocessed on every change.

---

## Why Vite Still Bundles for Production

You might wonder: if native ES Modules work so well in development, why not ship them that way to users too?

Even though native ESM is now widely supported, shipping unbundled ESM in production is still inefficient (even with HTTP/2) due to the additional network round trips caused by nested imports.

Think of it this way: if your app has 200 modules, the browser would need to make 200 separate network requests, and some of those cannot start until earlier ones finish (because the browser has to read a file before it knows what that file imports). For a real user on the internet, this adds up to a noticeably slow initial load.

For production, Vite uses Rollup to bundle your code into a small number of files, removes unused code through tree-shaking, and minifies everything — so users download as little as possible, as fast as possible.

| | Development | Production |
|---|---|---|
| **Strategy** | Native ESM, no bundling | Bundled with Rollup |
| **Startup** | Instant | N/A — a one-time build step |
| **Goal** | Fast feedback for the developer | Fast loading for the user |

---

## Getting Started with Vite

### Prerequisites

You need [Node.js](https://nodejs.org/) installed (version 20.19 or higher, as required by the [current Vite documentation](https://vite.dev/guide/)).

### Create a new project

Run this in your terminal:

```bash
npm create vite@latest my-app
```

Vite will ask you two questions:
1. Which framework? (React, Vue, Svelte, or plain Vanilla JavaScript — all are valid)
2. JavaScript or TypeScript?

Then:

```bash
cd my-app
npm install
npm run dev
```

Your dev server starts, usually at `http://localhost:5173`.

### Project structure

```
my-app/
├── index.html        ← The starting point of your app
├── public/           ← Static files (images, fonts) served as-is
├── src/
│   ├── main.js       ← Where your JavaScript begins
│   └── style.css
├── package.json
└── vite.config.js    ← Optional Vite configuration
```

One thing worth noting: `index.html` lives in the root of the project, not in a `public` folder. Vite treats it as part of your source code and processes the `<script type="module">` tag inside it directly.

### The three commands

| Command | What it does |
|---|---|
| `npm run dev` | Starts the development server |
| `npm run build` | Builds your app for production into a `dist/` folder |
| `npm run preview` | Previews the production build locally before deploying |

---

## Summary

**ES Modules** are JavaScript's built-in way of splitting code across multiple files using `import` and `export`. They are part of the language standard, run natively in modern browsers, and give tools the ability to analyse and optimise your code before it reaches users.

**Vite** is a development tool that is built around ES Modules from the ground up. During development it skips bundling entirely — serving your files individually as native modules — which makes it start instantly and update in milliseconds. For production, it uses Rollup to bundle everything into optimised files that load fast for end users.

The connection between the two is direct: Vite's speed advantage exists *because* ES Modules are natively understood by modern browsers. Without that browser support, Vite's approach would not be possible.

---

## Further Reading

- [MDN — JavaScript Modules Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)
- [Vite Official Documentation](https://vite.dev/guide/)
- [Why Vite — Official Explanation](https://vite.dev/guide/why)
- [Node.js — ECMAScript Modules](https://nodejs.org/api/esm.html)
- [ES Modules: A Cartoon Deep-Dive — Mozilla Hacks](https://hacks.mozilla.org/2018/03/es-modules-a-cartoon-deep-dive/)
