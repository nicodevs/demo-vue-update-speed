# demo-vue-update-speed

**What this shows:** how long it takes to update **one node** out of a grid of **10,000 nodes**.

Each demo renders a grid of 10,000 blocks. Clicking **Go** flips a single cell's background color and measures how long Vue takes to patch that one change to the DOM.

This demo is part of my talk at [FrontendNation.com](FrontendNation.com). Find the slides and article here: [Vue Vapor, Goodbye Virtual DOM!](https://nicodevs.com/frontendnation)

## The three demos

| Folder                         | Vue version | Renderer    |
| ------------------------------ | ----------- | ----------- |
| [`vue-35`](vue-35)             | 3.5         | Virtual DOM |
| [`vue-36-vdom`](vue-36-vdom)   | 3.6         | Virtual DOM |
| [`vue-36-vapor`](vue-36-vapor) | 3.6         | Vapor Mode  |

Apart from the Vue version and the Vapor flag, the three apps are identical.

## Run one

```bash
cd vue-36-vapor   # or vue-35 / vue-36-vdom
npm install       # first time only
npm run build
npm run preview   # → http://localhost:5173
```

> Use `npm run build` + `npm run preview` (a **production** build). `npm run dev` works too, but dev mode adds overhead and the numbers are not representative.

## Compare them

Open two demos in side by side tabs and click **Go** a few times in each. The update time in milliseconds is shown next to the button. Updating one node is where Vapor wins big: the Virtual DOM pays to walk the whole grid even for a single change, while Vapor touches just the one node.

Exact milliseconds depend on your machine and browser timer precision (`performance.now()` is clamped to ~0.1 ms in Chrome and ~1 ms in Firefox), so the **ratio** between renderers is the point, not the absolute number.
