# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
yarn install          # install dependencies
npm run build         # bundle client → public/animations-<timestamp>.js  (required before start)
npm start             # nodemon server.js → http://localhost:7007
```

There is no watch mode — every client change requires a manual `npm run build`. There is no test suite; `npm run test --if-present` is a no-op.

## Build System

Webpack captures a unix timestamp at build time, writes it to `./buildID`, and names the output bundle `public/animations-<timestamp>.js`. On startup, `server.js` reads `buildID` and injects the matching `<script>` tag via `public/html.js`. If `buildID` and the bundle filename are out of sync the page will 404 the script — always rebuild after pulling.

## Architecture

**Entry point:** `client/bubbleSort.js` is the sole Webpack entry. Despite the name it contains bubble sort, selection sort, the Konva canvas setup, and all event wiring. `client/selectionSort.js` and `client/index.js` are dead files not imported anywhere.

**Rendering:** Konva.js draws bars as `Rect` objects anchored to the bottom of the canvas (`height` is negative). Two module-level arrays — `positionArray` and `shapeArray` — are the source of truth for each bar's logical x-position and its Konva shape reference. Every swap must update both arrays to keep them in sync.

**Animation engine (`client/utils/animate.js`):** `animate(callback, arr, setComplete)` drives a `requestAnimationFrame` loop that moves exactly two shapes simultaneously — `arr[0]` moves right (+1 px/frame), `arr[1]` moves left (−1 px/frame) — until both reach their `end` positions. It is exported as a Promise via `animatedPromise`. The two-shape constraint means algorithms that shift elements in place (insertion sort, etc.) need a modified version.

**Event handling:** One delegated click listener on `.js-button-container` reads the clicked button's CSS class, looks it up in `classToSortMap` (`client/utils/classToSortType.js`) to get a sort-type string, then resolves that string to an async function via `sortTypeMapper` in `bubbleSort.js`.

**Module systems:** Client code uses ES6 `import`/`export` (Babel/Webpack). Server code (`server.js`, `public/html.js`, `webpack.config.js`) uses CommonJS. Do not mix them within a file.

## Adding a Sorting Algorithm

1. Implement `async function mySort(array, sortFunction)` in `client/bubbleSort.js`. Validate input with `Object.prototype.toString.call(array) !== '[object Array]'` and throw `TypeError`. For each swap `await animate(animationCallback, [{shape, start, end}, {shape, start, end, reverse: true}])`, then update both `positionArray` and `shapeArray`.
2. Add to `sortTypeMapper` in `bubbleSort.js`.
3. Add `'js-my-sort': 'mySort'` to `classToSortMap` in `client/utils/classToSortType.js`.
4. The six planned algorithms already have buttons in `public/html.js`; only add a new `<button>` for anything beyond those six.
5. `npm run build`.

## Conventions

- Constants: `SCREAMING_SNAKE_CASE` (`BAR_WIDTH = 25`, `MARGIN = 1`)
- CSS hook classes: `js-` prefix (`js-bubble-sort`, `js-button-container`)
- Prefer `const`/`let`; existing code uses `var`
