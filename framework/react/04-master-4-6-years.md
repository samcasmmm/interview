# 🔴 React Interview Preparation — Master Level (4–6+ Years Experience)

> Senior & Staff Frontend Architect interview guide covering Custom React Reconciler (`react-reconciler`), React Compiler (auto-memoization internals), RSC Flight Wire Protocol, Selective Hydration & Streaming Internals, Concurrent Tearing & Priority Inversion, Micro-Frontend Federation & Version Skew, Enterprise Design Systems, Fine-Grained Signal vs VDOM Architectures, Custom Renderers (Canvas/PDF/Terminal), Security Hardening (CSP/XSS/Taint), and Large-Scale Observability.

---

## 📑 Table of Contents

- [Q01. How does the React Compiler (formerly React Forget) automatically memoize components and values at compile time?](#q01-how-does-the-react-compiler-formerly-react-forget-automatically-memoize-components-and-values-at-compile-time)
- [Q02. How do you build a custom React Renderer using `react-reconciler` (e.g., for Canvas, PDF, or Terminal)?](#q02-how-do-you-build-a-custom-react-renderer-using-react-reconciler-eg-for-canvas-pdf-or-terminal)
- [Q03. How does the React Server Components (RSC) Flight Wire Format serialize trees, promises, and Client References?](#q03-how-does-the-react-server-components-rsc-flight-wire-format-serialize-trees-promises-and-client-references)
- [Q04. How does React's Scheduler (`MessageChannel` + 5ms time-slicing) cooperate with the browser's frame budget?](#q04-how-does-reacts-scheduler-messagechannel--5ms-time-slicing-cooperate-with-the-browsers-frame-budget)
- [Q05. How does React prevent Hook state corruption and handle state queues inside Fiber (`updateQueue`)?](#q05-how-does-react-prevent-hook-state-corruption-and-handle-state-queues-inside-fiber-updatequeue)
- [Q06. What is the difference between React's VDOM + Fiber model and fine-grained Signals (Solid/Preact Signals)?](#q06-what-is-the-difference-between-reacts-vdom--fiber-model-and-fine-grained-signals-solidpreact-signals)
- [Q07. How do you design a zero-re-render external store subscription layer with selector equality and slice isolation?](#q07-how-do-you-design-a-zero-re-render-external-store-subscription-layer-with-selector-equality-and-slice-isolation)
- [Q08. How does React handle Priority Inversion and Lane Rebasing when high-priority updates interrupt transitions?](#q08-how-does-react-handle-priority-inversion-and-lane-rebasing-when-high-priority-updates-interrupt-transitions)
- [Q09. How do you architect an enterprise Design System library supporting RSC, Tree-Shaking, `'use client'`, and CSS Layers?](#q09-how-do-you-architect-an-enterprise-design-system-library-supporting-rsc-tree-shaking-use-client-and-css-layers)
- [Q10. How do you architect Micro-Frontends in React using Module Federation without React singleton version conflicts?](#q10-how-do-you-architect-micro-frontends-in-react-using-module-federation-without-react-singleton-version-conflicts)
- [Q11. How do you prevent CSS and Global State collisions across independently deployed React Micro-Frontends?](#q11-how-do-you-prevent-css-and-global-state-collisions-across-independently-deployed-react-micro-frontends)
- [Q12. How does React 19 Resource Preloading (`preload`, `preinit`, `prefetchDNS`) eliminate render-then-fetch waterfalls?](#q12-how-does-react-19-resource-preloading-preload-preinit-prefetchdns-eliminate-render-then-fetch-waterfalls)
- [Q13. How does React 19 native Document Metadata (`<title>`, `<meta>`, `<link>`) hoisting work during streaming?](#q13-how-does-react-19-native-document-metadata-title-meta-link-hoisting-work-during-streaming)
- [Q14. How do you implement Streaming SSR with `renderToPipeableStream`, error recovery, and bot vs user handling?](#q14-how-do-you-implement-streaming-ssr-with-rendertopipeablestream-error-recovery-and-bot-vs-user-handling)
- [Q15. How do `<Offscreen>` / `<Activity>` semantics preserve hidden component state without keeping DOM animations active?](#q15-how-do-offscreen--activity-semantics-preserve-hidden-component-state-without-keeping-dom-animations-active)
- [Q16. How do you synchronize real-time collaborative state (CRDTs / Yjs) with React without 60fps re-render storms?](#q16-how-do-you-synchronize-real-time-collaborative-state-crdts--yjs-with-react-without-60fps-re-render-storms)
- [Q17. How do you build an offline-first React architecture with IndexedDB (Dexie), optimistic queues, and conflict sync?](#q17-how-do-you-build-an-offline-first-react-architecture-with-indexeddb-dexie-optimistic-queues-and-conflict-sync)
- [Q18. How do you build security boundaries with React Taint APIs (`taintObjectReference`, `taintUniqueValue`)?](#q18-how-do-you-build-security-boundaries-with-react-taint-apis-taintobjectreference-taintuniquevalue)
- [Q19. How do you enforce strict Content Security Policy (CSP) with nonces in SSR React applications?](#q19-how-do-you-enforce-strict-content-security-policy-csp-with-nonces-in-ssr-react-applications)
- [Q20. How do you architect headless UI primitives with state machines (XState) for complex accessible widgets?](#q20-how-do-you-architect-headless-ui-primitives-with-state-machines-xstate-for-complex-accessible-widgets)
- [Q21. How do you solve the "Context Selector" problem natively before/without third-party stores?](#q21-how-do-you-solve-the-context-selector-problem-natively-beforewithout-third-party-stores)
- [Q22. How do you handle `ViewTransitions` API integration cleanly with React state and router updates?](#q22-how-do-you-handle-viewtransitions-api-integration-cleanly-with-react-state-and-router-updates)
- [Q23. How do you instrument Real User Monitoring (RUM) for React hydration duration, Long Animation Frames (LoAF), and INP?](#q23-how-do-you-instrument-real-user-monitoring-rum-for-react-hydration-duration-long-animation-frames-loaf-and-inp)
- [Q24. How do you design zero-downtime React SPA deployments without `ChunkLoadError` crashes (Asset Version Skew)?](#q24-how-do-you-design-zero-downtime-react-spa-deployments-without-chunkloaderror-crashes-asset-version-skew)
- [Q25. How do you scale form state with 500+ dynamic fields (spreadsheets/builders) at 60fps in React?](#q25-how-do-you-scale-form-state-with-500-dynamic-fields-spreadsheetsbuilders-at-60fps-in-react)
- [Q26. How do you implement deterministic React SSR caching (`renderToReadableStream` + fragment memoization) at high QPS?](#q26-how-do-you-implement-deterministic-react-ssr-caching-rendertoreadablestream--fragment-memoization-at-high-qps)
- [Q27. How do you handle WebAssembly (WASM) integration inside React hooks with zero memory leaks?](#q27-how-do-you-handle-webassembly-wasm-integration-inside-react-hooks-with-zero-memory-leaks)
- [Q28. How do you execute large-scale React codebase migrations (e.g., React 17/18 -> 19, `forwardRef` removal) using jscodeshift AST codemods?](#q28-how-do-you-execute-large-scale-react-codebase-migrations-eg-react-1718---19-forwardref-removal-using-jscodeshift-ast-codemods)
- [Q29. How do you prevent React event system pitfalls when mixing native DOM listeners, Shadow DOM, and React Portals?](#q29-how-do-you-prevent-react-event-system-pitfalls-when-mixing-native-dom-listeners-shadow-dom-and-react-portals)
- [Q30. How do you architect internationalized (i18n) RTL/LTR React apps with ICU message formatting and zero bundle bloat?](#q30-how-do-you-architect-internationalized-i18n-rtlltr-react-apps-with-icu-message-formatting-and-zero-bundle-bloat)
- [Q31. How do you handle React `useEffect` and StrictMode compatibility when wrapping imperative WebGL / Three.js / Mapbox engines?](#q31-how-do-you-handle-react-useeffect-and-strictmode-compatibility-when-wrapping-imperative-webgl--threejs--mapbox-engines)
- [Q32. How do you build a plugin / extension architecture in React with sandboxed untrusted third-party widgets?](#q32-how-do-you-build-a-plugin--extension-architecture-in-react-with-sandboxed-untrusted-third-party-widgets)
- [Q33. How do you benchmark React rendering bottlenecks in CI to catch performance regressions before merge?](#q33-how-do-you-benchmark-react-rendering-bottlenecks-in-ci-to-catch-performance-regressions-before-merge)
- [Q34. What are the core architectural invariants of React (Rules of React) and why does violating them break compiler & concurrent guarantees?](#q34-what-are-the-core-architectural-invariants-of-react-rules-of-react-and-why-does-violating-them-break-compiler--concurrent-guarantees)

---

### Q01. How does the React Compiler (formerly React Forget) automatically memoize components and values at compile time?

#### Answer:
The **React Compiler** (`babel-plugin-react-compiler`) is an ahead-of-time optimizing compiler that analyzes JavaScript/TypeScript via **High-Level Intermediate Representation (HIR)** and **Control Flow / Data Flow / Alias Analysis**.
- Whenever a component follows the **Rules of React** (pure renders, immutable props/state), the compiler automatically transforms expressions and JSX elements into fine-grained memoized cache slots via `react/compiler-runtime`'s `c(size)` hook (`$[0]`, `$[1]`, ...).
- Unlike manual `React.memo` + `useCallback`, it memoizes **sub-expressions and JSX chunks individually**, even across conditional branches where manual `useMemo` cannot be called!

#### Example:
```tsx
// Source code (no manual useMemo / React.memo needed)
function ProductCard({ product, onBuy }: { product: { name: string }; onBuy: () => void }) {
  return <button onClick={onBuy}>{product.name}</button>;
}

// Conceptual compiled output from React Compiler
import { c as _c } from 'react/compiler-runtime';
function CompiledProductCard(t0) {
  const $ = _c(4);
  const { product, onBuy } = t0;
  let t1;
  if ($[0] !== onBuy || $[1] !== product.name) {
    t1 = <button onClick={onBuy}>{product.name}</button>;
    $[0] = onBuy;
    $[1] = product.name;
    $[2] = t1;
  } else {
    t1 = $[2];
  }
  return t1;
}
```

---

### Q02. How do you build a custom React Renderer using `react-reconciler` (e.g., for Canvas, PDF, or Terminal)?

#### Answer:
React's core (`react` package) is platform-agnostic: it builds element trees and schedules Fiber updates, while **`react-reconciler`** delegates actual host tree mutations to a **`HostConfig`** object you implement (`createInstance`, `appendInitialChild`, `commitUpdate`, `removeChild`, `prepareForCommit`, etc.). This is exactly how `react-dom`, `react-native`, `react-three-fiber`, and `ink` (terminal CLI) work.

#### Example:
```ts
import Reconciler from 'react-reconciler';

// Minimal custom HostConfig targeting an in-memory JSON scene graph
const SceneReconciler = Reconciler({
  supportsMutation: true,
  createInstance(type, props) {
    return { type, props: { ...props }, children: [] as unknown[] };
  },
  createTextInstance(text) {
    return { type: 'TEXT', value: text };
  },
  appendInitialChild(parent, child) {
    parent.children.push(child);
  },
  appendChildToContainer(container, child) {
    container.children.push(child);
  },
  removeChildFromContainer(container, child) {
    container.children = container.children.filter((c: unknown) => c !== child);
  },
  prepareUpdate: () => true,
  commitUpdate(instance, _payload, _type, _oldProps, newProps) {
    instance.props = { ...newProps };
  },
  finalizeInitialChildren: () => false,
  prepareForCommit: () => null,
  resetAfterCommit() {},
  clearContainer(container) {
    container.children = [];
  },
} as any);
```

---

### Q03. How does the React Server Components (RSC) Flight Wire Format serialize trees, promises, and Client References?

#### Answer:
The **RSC Flight protocol** is a line-delimited streaming format (`text/x-component`) emitted by the server renderer:
- Each line begins with a chunk ID (`1:`, `2:`, ...) and a type tag:
  - **Module/Client Reference (`I`)**: Metadata telling the client bundler which JS chunk + export name to load (`1:I["/chunks/Button.js",["default"]]`).
  - **Element Tree (`J` or JSON array)**: Serialized JSX tree referencing `$L1` for lazy Client Components or `$@2` for unresolved streaming Promises.
- As awaited Promises resolve on the server, new rows stream down (`2:{"name":"Ada"}`), letting the client React reconciler patch suspended placeholders incrementally without buffering the whole response.

#### Example:
```text
1:I["app/LikeButton.tsx",["LikeButton"]]
2:D{"name":"Comments"}
0:["$","main",null,{"children":[["$","h1",null,{"children":"Post"}],["$","$L1",null,{"likes":42}],["$","$Sreact.suspense",null,{"fallback":["$","p",null,{"children":"Loading..."}],"children":"$L2"}]]}]
2:["$","ul",null,{"children":[["$","li",null,{"children":"Great read!"}]]}]
```

---

### Q04. How does React's Scheduler (`MessageChannel` + 5ms time-slicing) cooperate with the browser's frame budget?

#### Answer:
In Concurrent Mode, React's `scheduler` package yields control back to the browser roughly every **5ms** (`shouldYieldToHost()` checks `performance.now() - startTime >= 5`).
- Why **`MessageChannel`** instead of `setTimeout(fn, 0)`? Browsers clamp nested `setTimeout(..., 0)` calls to a minimum **4ms delay**, wasting frame budget. `MessageChannel.port2.postMessage(null)` schedules a clean macrotask immediately after the browser finishes processing pending input events and painting the current frame.

#### Example:
```ts
// Simplified Scheduler time-slicing loop
const FRAME_INTERVAL_MS = 5;
let startTime = 0;

function shouldYieldToHost(): boolean {
  return performance.now() - startTime >= FRAME_INTERVAL_MS;
}

function workLoop(workQueue: Array<() => boolean>) {
  startTime = performance.now();
  while (workQueue.length > 0 && !shouldYieldToHost()) {
    const hasMore = workQueue[0]();
    if (!hasMore) workQueue.shift();
  }
  if (workQueue.length > 0) {
    // Yield to browser paint & input, then resume via MessageChannel
    channel.port2.postMessage(null);
  }
}
const channel = new MessageChannel();
channel.port1.onmessage = () => workLoop(pendingWork);
```

---

### Q05. How does React prevent Hook state corruption and handle state queues inside Fiber (`updateQueue`)?

#### Answer:
Each `useState` / `useReducer` hook corresponds to a `Hook` node in `fiber.memoizedState` (singly linked list). Pending `setState` calls are appended to a **circular singly linked list (`hook.queue.pending`)**.
- During Concurrent rendering, if a high-priority update arrives while a low-priority transition is paused, React keeps a `baseState` and `baseQueue` on the hook so **no update is ever dropped**: low-priority updates skipped during an urgent pass are replayed cleanly in exact chronological order on the subsequent transition render pass.

#### Example:
```ts
// Conceptual Fiber Hook & Circular Update Queue
interface HookUpdate<S> {
  lane: number;
  action: S | ((prev: S) => S);
  next: HookUpdate<S> | null;
}

interface Hook<S> {
  memoizedState: S;
  baseState: S;
  baseQueue: HookUpdate<S> | null;
  queue: { pending: HookUpdate<S> | null };
  next: Hook<unknown> | null;
}
```

---

### Q06. What is the difference between React's VDOM + Fiber model and fine-grained Signals (Solid/Preact Signals)?

#### Answer:
- **React (VDOM + Fiber)**: Re-executes component functions top-down from the state owner, diffs lightweight element trees, and relies on memoization/React Compiler to skip unchanged subtrees. Coarse-grained by default, enabling pure functional programming, time-slicing, and easy server/client parity.
- **Fine-grained Signals (SolidJS / Svelte 5 Runes)**: Component setup runs **once**; reactive primitives (`signal`, `effect`) build a runtime dependency graph connecting state directly to individual DOM text/attribute bindings. Updates mutate only affected DOM nodes in $O(1)$ without VDOM diffing, at the cost of requiring wrapper getters (`count()`) and careful proxy/reactivity rules.

#### Example:
```tsx
// React model: function re-runs when `count` updates; React diffs returned JSX
function ReactCounter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount((c) => c + 1)}>{count}</button>;
}

// Fine-grained Signal mental model: setup runs once; only the text node subscribes
// function SignalCounter() {
//   const [count, setCount] = createSignal(0);
//   return <button onClick={() => setCount(c => c + 1)}>{count()}</button>;
// }
```

---

### Q07. How do you design a zero-re-render external store subscription layer with selector equality and slice isolation?

#### Answer:
Build a minimal pub-sub store exposing `getState`, `setState`, and `subscribe`, paired with `useSyncExternalStoreWithSelector` (or a selector hook using `useSyncExternalStore` + cached equality check). Components re-render **only** when the selected slice fails `Object.is` (or shallow equality), keeping unrelated UI completely idle during high-frequency updates.

#### Example:
```tsx
import { useRef, useSyncExternalStore } from 'react';

export function createStore<T>(initialState: T) {
  let state = initialState;
  const listeners = new Set<() => void>();

  const getState = () => state;
  const setState = (updater: (prev: T) => T) => {
    const next = updater(state);
    if (!Object.is(next, state)) {
      state = next;
      listeners.forEach((l) => l());
    }
  };
  const subscribe = (listener: () => void) => {
    listeners.add(listener);
    return () => listeners.delete(listener);
  };

  function useSelector<S>(selector: (s: T) => S): S {
    const cacheRef = useRef<{ hasValue: boolean; value: S }>({ hasValue: false, value: undefined as S });
    return useSyncExternalStore(subscribe, () => {
      const nextSlice = selector(getState());
      if (cacheRef.current.hasValue && Object.is(cacheRef.current.value, nextSlice)) {
        return cacheRef.current.value;
      }
      cacheRef.current = { hasValue: true, value: nextSlice };
      return nextSlice;
    });
  }

  return { getState, setState, subscribe, useSelector };
}
```

---

### Q08. How does React handle Priority Inversion and Lane Rebasing when high-priority updates interrupt transitions?

#### Answer:
Suppose a slow transition updates `A -> B` (`TransitionLane`), gets interrupted mid-render by a high-priority click updating `B -> C` (`SyncLane`). If React committed `C` first and then committed the stale transition (`B`), the click would vanish (**priority inversion**).
- React prevents this via **Lane Rebasing**:
  1. During the `SyncLane` pass, React skips `TransitionLane` updates *and* saves them on `hook.baseQueue` along with any updates that depended on them.
  2. After `SyncLane` commits, React re-runs the `TransitionLane` pass starting from `baseState` so the transition cleanly replays on top of the committed state without losing either update.

#### Example:
```tsx
function RebaseExample() {
  const [text, setText] = useState('');

  // 1. Transition queues: prev => prev + '[T]'
  // 2. Urgent click queues: prev => prev + '[U]'
  // Sync pass skips [T], commits '[U]', keeps [T] + [U] in baseQueue so final state is '[T][U]' in causal order!
  return (
    <div>
      <button onClick={() => startTransition(() => setText((p) => p + '[T]'))}>Transition</button>
      <button onClick={() => setText((p) => p + '[U]')}>Urgent</button>
      <p>{text}</p>
    </div>
  );
}
```

---

### Q09. How do you architect an enterprise Design System library supporting RSC, Tree-Shaking, `'use client'`, and CSS Layers?

#### Answer:
Enterprise React component libraries (`@acme/ui`) must work in Vite SPAs, Next.js App Router (RSC), and Remix:
1. **Per-component `'use client'` directives**: Put `'use client'` only on interactive components (preserved by Rollup/tsup `banner` or `rollup-plugin-preserve-directives`), keeping static layout/typography primitives usable inside Server Components.
2. **ESM + `sideEffects: false` + `exports` map**: Enables full tree-shaking across bundlers.
3. **CSS `@layer` (`@layer acme-ui { ... }`)**: Prevents specificity wars when consumers override styles with Tailwind CSS.

#### Example:
```json
// package.json for @acme/ui
{
  "name": "@acme/ui",
  "type": "module",
  "sideEffects": ["**/*.css"],
  "exports": {
    ".": { "types": "./dist/index.d.ts", "import": "./dist/index.js" },
    "./styles.css": "./dist/styles.css"
  }
}
```

---

### Q10. How do you architect Micro-Frontends in React using Module Federation without React singleton version conflicts?

#### Answer:
Sharing multiple copies of `react` in one browser tab causes *"Invalid hook call"* crashes because hooks read React's global `ReactSharedInternals` dispatcher. With **Webpack / Vite / Rspack Module Federation**:
- Configure `react` and `react-dom` as `singleton: true` with `requiredVersion` in `shared` so the host and all remotes bind to **one shared React runtime instance**.
- Wrap each remote entry inside its own **Error Boundary** and **`<Suspense>`** so a broken remote deployment cannot crash the shell application.

#### Example:
```ts
// module-federation.config.ts (Host & Remotes)
export const mfConfig = {
  name: 'checkout_remote',
  filename: 'remoteEntry.js',
  exposes: { './CheckoutWidget': './src/CheckoutWidget.tsx' },
  shared: {
    react: { singleton: true, requiredVersion: '^19.0.0' },
    'react-dom': { singleton: true, requiredVersion: '^19.0.0' },
  },
};
```

---

### Q11. How do you prevent CSS and Global State collisions across independently deployed React Micro-Frontends?

#### Answer:
1. **CSS Isolation**: Use CSS Modules with a unique build prefix (`localIdentName: 'mf_orders_[name]_[local]_[hash:base64:5]'`), Tailwind `prefix: 'ord-'`, or Shadow DOM mounting for untrusted remotes.
2. **State Isolation**: Avoid sharing Redux stores across team boundaries (creates tight release coupling). Communicate across MFEs via **URL parameters**, a typed **CustomEvent bus**, or minimal immutable props passed from the host shell.

#### Example:
```ts
// Typed cross-MFE event contract (zero shared Redux coupling)
export function emitCartUpdated(totalItems: number) {
  window.dispatchEvent(
    new CustomEvent<{ totalItems: number }>('mfe:cart-updated', { detail: { totalItems } })
  );
}
```

---

### Q12. How does React 19 Resource Preloading (`preload`, `preinit`, `prefetchDNS`) eliminate render-then-fetch waterfalls?

#### Answer:
React 19 provides first-class resource hint APIs in `react-dom` (`prefetchDNS`, `preconnect`, `preload`, `preinit`) that hoist `<link rel="preload">` / `<link rel="stylesheet">` tags into `<head>` during both SSR streaming and client rendering — starting font, stylesheet, and script downloads **while components are still streaming** rather than waiting for hydration.

#### Example:
```tsx
import { preconnect, preload, preinit } from 'react-dom';

export function CheckoutModalTrigger() {
  // Hint browser early before user opens modal or heavy chunk executes
  preconnect('https://js.stripe.com');
  preload('/fonts/inter-var.woff2', { as: 'font', type: 'font/woff2', crossOrigin: 'anonymous' });
  preinit('/styles/checkout.css', { as: 'style', precedence: 'medium' });

  return <button>Open Checkout</button>;
}
```

---

### Q13. How does React 19 native Document Metadata (`<title>`, `<meta>`, `<link>`) hoisting work during streaming?

#### Answer:
Before React 19, updating `<head>` from deep nested components required third-party libraries (`react-helmet-async`) that broke easily with streaming SSR. In **React 19**, rendering `<title>`, `<meta>`, or `<link>` inside **any** component causes React to automatically hoist those tags into `<head>` (deduplicating/ordering stylesheets via `precedence`) on both server streaming and client renders.

#### Example:
```tsx
export function ArticleView({ title, summary }: { title: string; summary: string }) {
  return (
    <article>
      <title>{`${title} | Engineering Blog`}</title>
      <meta name="description" content={summary} />
      <h1>{title}</h1>
    </article>
  );
}
```

---

### Q14. How do you implement Streaming SSR with `renderToPipeableStream`, error recovery, and bot vs user handling?

#### Answer:
In custom Node/Express SSR servers, `renderToPipeableStream` (React 18+) supports:
- **`onShellReady`**: Fires as soon as synchronous markup outside `<Suspense>` is ready — stream immediately to real human browsers for low TTFB.
- **`onAllReady`**: Fires after every `<Suspense>` boundary settles — wait for this for search-engine crawlers (`isbot(ua)`) so bots receive 100% complete HTML.
- **`onShellError` / `onError`**: Fall back to CSR shell or log HTTP 500 cleanly without crashing the Node process.

#### Example:
```tsx
import { renderToPipeableStream } from 'react-dom/server';
import type { Request, Response } from 'express';
import { App } from './App';

export function handleSsr(req: Request, res: Response, isBot: boolean) {
  let didError = false;

  const { pipe, abort } = renderToPipeableStream(<App url={req.url} />, {
    bootstrapScripts: ['/assets/client.js'],
    onShellReady() {
      if (!isBot) {
        res.statusCode = didError ? 500 : 200;
        res.setHeader('Content-Type', 'text/html');
        pipe(res);
      }
    },
    onAllReady() {
      if (isBot) {
        res.statusCode = didError ? 500 : 200;
        res.setHeader('Content-Type', 'text/html');
        pipe(res);
      }
    },
    onShellError() {
      res.status(500).send('<!doctype html><div id="root"></div><script src="/assets/client.js"></script>');
    },
    onError(err) {
      didError = true;
      console.error('SSR stream error:', err);
    },
  });

  setTimeout(() => abort(), 10_000);
}
```

---

### Q15. How do `<Offscreen>` / `<Activity>` semantics preserve hidden component state without keeping DOM animations active?

#### Answer:
In classic React, conditional rendering (`{isTabOpen && <Tab />}`) unmounts `<Tab />` and destroys scroll position and form drafts; hiding via CSS (`display: none`) keeps `useEffect` timers, subscriptions, and video/animation frames burning CPU in the background. React's experimental **`<Activity mode="hidden" | "visible">`** (formerly `<Offscreen>`) hides the DOM via `display: none` **while running `useEffect` cleanups** (pausing subscriptions/timers) and pre-rendering hidden tabs at `IdleLane` priority while keeping internal state intact!

#### Example:
```tsx
// Conceptual React <Activity> usage for instant tab switching with state preservation
// import { unstable_Activity as Activity } from 'react';
function TabContainer({ activeTab }: { activeTab: 'feed' | 'settings' }) {
  return (
    <>
      {/* When mode="hidden", effects clean up & DOM hides, yet state & scroll remain preserved */}
      {/* <Activity mode={activeTab === 'feed' ? 'visible' : 'hidden'}><FeedTab /></Activity> */}
      {/* <Activity mode={activeTab === 'settings' ? 'visible' : 'hidden'}><SettingsTab /></Activity> */}
      {activeTab === 'feed' ? <FeedTab /> : <SettingsTab />}
    </>
  );
}
```

---

### Q16. How do you synchronize real-time collaborative state (CRDTs / Yjs) with React without 60fps re-render storms?

#### Answer:
Collaborative whiteboards or rich-text editors (Yjs / Automerge) fire dozens of binary CRDT updates per second. Pushing every peer cursor movement into React `useState` at the root triggers 60fps full-tree reconciliation.
- **Architecture**: Keep the CRDT `Y.Doc` outside React, bind high-frequency cursor/canvas layers directly via refs or fine-grained `useSyncExternalStore` subscriptions per entity ID, and throttle coarse React HUD updates (collaborator avatars, save status).

#### Example:
```tsx
import { useEffect, useState } from 'react';
import * as Y from 'yjs';

export function useYArray<T>(yArray: Y.Array<T>): T[] {
  const [items, setItems] = useState<T[]>(() => yArray.toArray());

  useEffect(() => {
    const sync = () => setItems(yArray.toArray());
    yArray.observe(sync);
    return () => yArray.unobserve(sync);
  }, [yArray]);

  return items;
}
```

---

### Q17. How do you build an offline-first React architecture with IndexedDB (Dexie), optimistic queues, and conflict sync?

#### Answer:
1. Store canonical local records in **IndexedDB** (e.g., `Dexie`) and subscribe reactively with `useLiveQuery` so UI reads from disk in $<5\text{ms}$ even offline.
2. Enqueue every local mutation (`CREATE_WORKOUT`, `UPDATE_SET`) into an `outbox` table with a client-generated UUID (`idempotencyKey`) and Lamport/updatedAt timestamp.
3. A background sync worker flushes the `outbox` sequentially when `navigator.onLine` returns, resolving server conflicts deterministically.

#### Example:
```tsx
import Dexie, { type EntityTable } from 'dexie';
import { useLiveQuery } from 'dexie-react-hooks';

interface Note {
  id: string;
  title: string;
  synced: 0 | 1;
}

const db = new Dexie('OfflineNotesDB') as Dexie & { notes: EntityTable<Note, 'id'> };
db.version(1).stores({ notes: 'id, synced' });

export function NotesList() {
  const notes = useLiveQuery(() => db.notes.toArray(), []);

  const addNote = async (title: string) => {
    await db.notes.add({ id: crypto.randomUUID(), title, synced: 0 });
  };

  return (
    <div>
      <button onClick={() => addNote('Offline Note')}>Add</button>
      <ul>{notes?.map((n) => <li key={n.id}>{n.title} ({n.synced ? 'Synced' : 'Pending'})</li>)}</ul>
    </div>
  );
}
```

---

### Q18. How do you build security boundaries with React Taint APIs (`taintObjectReference`, `taintUniqueValue`)?

#### Answer:
In RSC architectures, passing a raw database ORM entity from a Server Component to a `'use client'` component leaks hidden columns (`passwordHash`, `stripeSecret`, `internalNotes`) over the Flight network stream. Calling `experimental_taintObjectReference` or `experimental_taintUniqueValue` on sensitive server objects throws an immediate server error if any developer accidentally passes them across a Client boundary, enforcing **DTO projection**.

#### Example:
```ts
import { experimental_taintObjectReference, experimental_taintUniqueValue } from 'react';

export async function getProtectedUser(userId: string) {
  const user = await db.user.findUnique({ where: { id: userId } });
  if (!user) return null;

  experimental_taintObjectReference('Do not pass raw DB user row to Client Components', user);
  experimental_taintUniqueValue('Do not leak API key to client', user, user.apiSecret);

  return {
    raw: user,
    toPublicDto: () => ({ id: user.id, name: user.name }),
  };
}
```

---

### Q19. How do you enforce strict Content Security Policy (CSP) with nonces in SSR React applications?

#### Answer:
A strict CSP (`script-src 'nonce-...' 'strict-dynamic'`) blocks injected inline `<script>` tags from XSS attacks. In SSR React (`renderToPipeableStream` / `renderToReadableStream`), generate a cryptographically random per-request `nonce`, set the `Content-Security-Policy` HTTP header, and pass `{ nonce }` into React's stream options so React automatically attaches `nonce="..."` to its inline hydration/streaming `<script>` chunks.

#### Example:
```tsx
import crypto from 'node:crypto';
import { renderToPipeableStream } from 'react-dom/server';

const nonce = crypto.randomBytes(16).toString('base64');
res.setHeader('Content-Security-Policy', `script-src 'nonce-${nonce}' 'strict-dynamic'; object-src 'none';`);

const { pipe } = renderToPipeableStream(<App />, {
  nonce, // React attaches this nonce to bootstrap & Suspense inline scripts
  bootstrapScripts: ['/client.js'],
});
```

---

### Q20. How do you architect headless UI primitives with state machines (XState) for complex accessible widgets?

#### Answer:
Complex widgets like multi-step checkout wizards, comboboxes, or drag-and-drop dialogs suffer from boolean-flag explosions (`isOpen && !isClosing && isLoading`). Modeling states and guarded transitions explicitly in a finite state machine (XState + `@xstate/react`) eliminates impossible UI states and decouples interaction logic from styling.

#### Example:
```tsx
import { setup } from 'xstate';
import { useMachine } from '@xstate/react';

const uploadMachine = setup({}).createMachine({
  id: 'upload',
  initial: 'idle',
  states: {
    idle: { on: { SUBMIT: 'uploading' } },
    uploading: { on: { SUCCESS: 'done', FAIL: 'error', CANCEL: 'idle' } },
    done: { on: { RESET: 'idle' } },
    error: { on: { SUBMIT: 'uploading' } },
  },
});

export function UploadController() {
  const [snapshot, send] = useMachine(uploadMachine);
  return (
    <button onClick={() => send({ type: 'SUBMIT' })} disabled={snapshot.matches('uploading')}>
      State: {String(snapshot.value)}
    </button>
  );
}
```

---

### Q21. How do you solve the "Context Selector" problem natively before/without third-party stores?

#### Answer:
Native `useContext(Ctx)` re-renders every consumer when any property in `Ctx` changes. To build a native selector Context without external libraries: store state inside a mutable `useRef` in the Provider, maintain a `Set<() => void>` of listener callbacks, emit notifications in `useLayoutEffect` (or inside `setState`), and consume slices using `useSyncExternalStore` inside a custom `useContextSelector` hook!

#### Example:
```tsx
import { createContext, useCallback, useContext, useRef, useSyncExternalStore, type ReactNode } from 'react';

function createSelectableContext<T>(initial: T) {
  const Ctx = createContext<{
    get: () => T;
    set: (fn: (prev: T) => T) => void;
    subscribe: (l: () => void) => () => void;
  } | null>(null);

  function Provider({ children }: { children: ReactNode }) {
    const stateRef = useRef(initial);
    const listeners = useRef(new Set<() => void>());
    const get = useCallback(() => stateRef.current, []);
    const set = useCallback((fn: (prev: T) => T) => {
      stateRef.current = fn(stateRef.current);
      listeners.current.forEach((l) => l());
    }, []);
    const subscribe = useCallback((l: () => void) => {
      listeners.current.add(l);
      return () => listeners.current.delete(l);
    }, []);
    const api = useRef({ get, set, subscribe }).current;
    return <Ctx.Provider value={api}>{children}</Ctx.Provider>;
  }

  function useSelector<S>(selector: (state: T) => S): S {
    const ctx = useContext(Ctx)!;
    return useSyncExternalStore(ctx.subscribe, () => selector(ctx.get()));
  }

  return { Provider, useSelector, Ctx };
}
```

---

### Q22. How do you handle `ViewTransitions` API integration cleanly with React state and router updates?

#### Answer:
The browser's `document.startViewTransition(() => ...)` captures a screenshot of the old DOM, runs the DOM mutation callback, and animates cleanly to the new DOM. Because React state updates are asynchronous, wrap `setState` inside **`flushSync`** inside `startViewTransition` (or wait for React's native `<ViewTransition>` component as it stabilizes) so the browser snapshots the exact post-render DOM.

#### Example:
```tsx
import { flushSync } from 'react-dom';

function navigateWithTransition(updateView: () => void) {
  if (!document.startViewTransition) {
    updateView();
    return;
  }
  document.startViewTransition(() => {
    flushSync(() => {
      updateView();
    });
  });
}
```

---

### Q23. How do you instrument Real User Monitoring (RUM) for React hydration duration, Long Animation Frames (LoAF), and INP?

#### Answer:
1. Measure hydration cost using `performance.mark('react-hydrate-start')` before `hydrateRoot` and `performance.measure(...)` inside a root `useEffect`.
2. Capture **INP** and **Long Animation Frames (LoAF)** via the browser's `PerformanceObserver` (`entryTypes: ['long-animation-frame', 'event']`) and send attribution (`scripts[0].sourceURL`, `target` selector) to OpenTelemetry / Sentry / Datadog.

#### Example:
```ts
// Browser RUM observer for Long Animation Frames (>50ms blocking frames)
if ('PerformanceObserver' in window && PerformanceObserver.supportedEntryTypes.includes('long-animation-frame')) {
  const observer = new PerformanceObserver((list) => {
    for (const entry of list.getEntries() as any[]) {
      if (entry.duration > 100) {
        navigator.sendBeacon('/api/rum', JSON.stringify({
          type: 'loaf',
          duration: entry.duration,
          blockingDuration: entry.blockingDuration,
          script: entry.scripts?.[0]?.sourceURL,
        }));
      }
    }
  });
  observer.observe({ type: 'long-animation-frame', buffered: true });
}
```

---

### Q24. How do you design zero-downtime React SPA deployments without `ChunkLoadError` crashes (Asset Version Skew)?

#### Answer:
When a user leaves Tab A open running build `v1` while CI deploys `v2` and deletes `v1`'s hashed lazy chunks (`Dashboard-abc123.js`), clicking a lazy route triggers `ChunkLoadError` / failed dynamic import!
- **Solutions**:
  1. Keep old hashed assets on S3/CDN for at least 7 days instead of overwriting/deleting on deploy.
  2. Wrap `React.lazy()` with a retry + graceful reload handler (or listen for `vite:preloadError`) inside an Error Boundary that prompts or performs a single guarded reload to fetch the new `index.html` manifest.

#### Example:
```ts
// Vite built-in preload error recovery for stale lazy chunks
window.addEventListener('vite:preloadError', () => {
  const key = 'chunk-reload-attempted';
  if (!sessionStorage.getItem(key)) {
    sessionStorage.setItem(key, '1');
    window.location.reload();
  }
});
```

---

### Q25. How do you scale form state with 500+ dynamic fields (spreadsheets/builders) at 60fps in React?

#### Answer:
Controlled top-level React `useState` across 500 inputs causes 500 input components to reconcile on every single keystroke.
- **Architecture**:
  1. Keep field values in a mutable store (`react-hook-form` or custom external store keyed by `fieldId`).
  2. Each cell subscribes **only** to its own `fieldId` via `useSyncExternalStore` or `useWatch({ name })`.
  3. Combine with **Virtualization** (`@tanstack/react-virtual`) so only the visible ~30 cells exist in the DOM at any instant.

#### Example:
```tsx
// Cell subscribes exclusively to its own key -> editing cell B4 never re-renders A1..Z20
function GridCell({ cellId, store }: { cellId: string; store: ReturnType<typeof createGridStore> }) {
  const value = store.useSelector((s) => s.cells[cellId] ?? '');
  return (
    <input
      value={value}
      onChange={(e) => store.setState((s) => ({ ...s, cells: { ...s.cells, [cellId]: e.target.value } }))}
    />
  );
}
```

---

### Q26. How do you implement deterministic React SSR caching (`renderToReadableStream` + fragment memoization) at high QPS?

#### Answer:
Running React SSR on every request caps throughput quickly. For high-QPS public pages:
1. Buffer/tee `renderToReadableStream` output in Edge/Node workers and store rendered HTML in Redis / CDN (`stale-while-revalidate`).
2. Cache pure expensive subtrees (like markdown AST-to-HTML or static footers) by props hash so `renderToString` isn't invoked per request.

#### Example:
```ts
const fragmentCache = new Map<string, string>();

export function renderCachedMarkdown(slug: string, renderFn: () => string): string {
  const hit = fragmentCache.get(slug);
  if (hit) return hit;
  const html = renderFn();
  fragmentCache.set(slug, html);
  return html;
}
```

---

### Q27. How do you handle WebAssembly (WASM) integration inside React hooks with zero memory leaks?

#### Answer:
WASM modules allocate linear memory outside V8's garbage collector. Any Rust/C++ struct allocated via `wasm-bindgen` or Emscripten must be explicitly freed (`.free()`). Wrap WASM initialization in a module-level singleton Promise and pair per-component WASM handles with `useEffect` cleanup (`handle.free()`).

#### Example:
```tsx
import { useEffect, useState } from 'react';

export function useWasmParser() {
  const [ready, setReady] = useState(false);

  useEffect(() => {
    let cancelled = false;
    let instance: { free: () => void } | null = null;

    import('./pkg/fast_parser').then(async (mod) => {
      await mod.default();
      if (cancelled) return;
      instance = new mod.ParserInstance();
      setReady(true);
    });

    return () => {
      cancelled = true;
      instance?.free(); // Explicitly release WASM heap memory
    };
  }, []);

  return ready;
}
```

---

### Q28. How do you execute large-scale React codebase migrations (e.g., React 17/18 -> 19, `forwardRef` removal) using jscodeshift AST codemods?

#### Answer:
Manual search-and-replace breaks on TypeScript generics and multi-line JSX. Write an **AST Codemod** with `jscodeshift` (or run official `npx codemod@latest react/19/migration-recipe`) that parses files into an AST, rewrites `React.forwardRef<Ref, Props>((props, ref) => ...)` into standard function components accepting `{ ref, ...props }`, and verifies type safety via `tsc --noEmit` in CI.

#### Example:
```ts
// Conceptual jscodeshift transform snippet
import type { API, FileInfo } from 'jscodeshift';

export default function transformer(file: FileInfo, api: API) {
  const j = api.jscodeshift;
  const root = j(file.source);

  root.find(j.CallExpression, { callee: { name: 'forwardRef' } }).forEach((path) => {
    const arrow = path.node.arguments[0];
    if (arrow && arrow.type === 'ArrowFunctionExpression' && arrow.params.length === 2) {
      // Rewrite (props, ref) => ... into ({ ref, ...props }) => ...
    }
  });

  return root.toSource();
}
```

---

### Q29. How do you prevent React event system pitfalls when mixing native DOM listeners, Shadow DOM, and React Portals?

#### Answer:
1. **React Portals bubble by React tree, NOT DOM tree**: Clicking inside a `<Modal>` rendered via `createPortal(..., document.body)` still triggers `onClick` on the parent `<Card>` in JSX! Call `e.stopPropagation()` on the portal overlay if parent click handlers shouldn't fire.
2. **Native `document.addEventListener` vs `e.stopPropagation()`**: Since React 17+, React attaches delegated listeners to the **root container** (not `document`). Stopping propagation on a native `document` listener vs React `SyntheticEvent` depends on capture/bubble order (`e.nativeEvent.stopImmediatePropagation()` when needed).

#### Example:
```tsx
export function PortalModal({ onClose }: { onClose: () => void }) {
  return createPortal(
    // Stops click from bubbling up through the React virtual tree to parent cards
    <div onClick={(e) => e.stopPropagation()} role="dialog">
      <button onClick={onClose}>Close</button>
    </div>,
    document.body
  );
}
```

---

### Q30. How do you architect internationalized (i18n) RTL/LTR React apps with ICU message formatting and zero bundle bloat?

#### Answer:
1. Never bundle 20 language JSON files into `main.js`; dynamically `import(\`./locales/\${locale}.json\`)` only the active locale.
2. Use **ICU MessageFormat** (`react-intl` / `i18next-icu`) to handle pluralization (`one`/`few`/`many`/`other`) and gender rules accurately across languages.
3. Use **CSS Logical Properties** (`margin-inline-start`, `padding-inline-end` instead of `margin-left`) alongside `<html dir={isRtl ? 'rtl' : 'ltr'}>` so RTL Arabic/Hebrew layouts flip automatically.

#### Example:
```tsx
import { IntlProvider, FormattedMessage } from 'react-intl';

const messages = {
  cartItems: '{count, plural, =0 {Empty cart} one {# item} other {# items}}',
};

export function CartBadge({ count }: { count: number }) {
  return (
    <IntlProvider locale="en" messages={messages}>
      <FormattedMessage id="cartItems" values={{ count }} />
    </IntlProvider>
  );
}
```

---

### Q31. How do you handle React `useEffect` and StrictMode compatibility when wrapping imperative WebGL / Three.js / Mapbox engines?

#### Answer:
WebGL contexts are scarce browser resources (browsers cap active WebGL contexts at ~8–16 per tab). Under React 18/19 `<StrictMode>`, effects run mount $\rightarrow$ cleanup $\rightarrow$ mount. If cleanup forgets `renderer.dispose()` / `map.remove()`, StrictMode immediately leaks GPU memory and hits context limits. Always create and dispose the engine cleanly inside `useEffect` and sync React prop updates in separate lightweight effects.

#### Example:
```tsx
import { useEffect, useRef } from 'react';

export function WebGLViewport({ zoom }: { zoom: number }) {
  const containerRef = useRef<HTMLDivElement>(null);
  const engineRef = useRef<{ setZoom: (z: number) => void; destroy: () => void } | null>(null);

  useEffect(() => {
    if (!containerRef.current) return;
    const engine = initImperativeEngine(containerRef.current);
    engineRef.current = engine;
    return () => {
      engine.destroy(); // Releases WebGL context cleanly under StrictMode!
      engineRef.current = null;
    };
  }, []);

  useEffect(() => {
    engineRef.current?.setZoom(zoom);
  }, [zoom]);

  return <div ref={containerRef} style={{ width: '100%', height: 400 }} />;
}
```

---

### Q32. How do you build a plugin / extension architecture in React with sandboxed untrusted third-party widgets?

#### Answer:
Rendering untrusted third-party React components directly in your app's JS context gives them full access to `document.cookie`, `localStorage`, and authenticated API tokens.
- **Safe Architecture**: Render untrusted widgets inside a **sandboxed `<iframe sandbox="allow-scripts">` on a separate origin**, communicating with the host React shell via a validated `window.postMessage` RPC bridge (checking `event.origin` and Zod-validating payloads).

#### Example:
```tsx
import { useEffect, useRef } from 'react';

export function SandboxedPlugin({ src, pluginOrigin }: { src: string; pluginOrigin: string }) {
  const iframeRef = useRef<HTMLIFrameElement>(null);

  useEffect(() => {
    const onMessage = (e: MessageEvent) => {
      if (e.origin !== pluginOrigin) return; // Strict origin check
      console.log('Validated plugin event:', e.data);
    };
    window.addEventListener('message', onMessage);
    return () => window.removeEventListener('message', onMessage);
  }, [pluginOrigin]);

  return <iframe ref={iframeRef} src={src} sandbox="allow-scripts" title="Plugin" />;
}
```

---

### Q33. How do you benchmark React rendering bottlenecks in CI to catch performance regressions before merge?

#### Answer:
Combine **Playwright performance traces** (CPU throttling 4x, measuring INP and commit duration via `<Profiler>`) or **Reassure** (for React/React Native render count & execution duration statistical comparisons against the `main` branch baseline). Fail the PR if key interactions exceed render-count budgets or frame-time thresholds.

#### Example:
```ts
// Playwright + CDP CPU throttle performance assertion
test('filter table stays under 50ms per keystroke', async ({ page }) => {
  await page.goto('/reports');
  const client = await page.context().newCDPSession(page);
  await client.send('Emulation.setCPUThrottlingRate', { rate: 4 });

  const duration = await page.evaluate(async () => {
    const t0 = performance.now();
    // trigger interaction & await next paint
    await new Promise((r) => requestAnimationFrame(() => requestAnimationFrame(r)));
    return performance.now() - t0;
  });

  expect(duration).toBeLessThan(100);
});
```

---

### Q34. What are the core architectural invariants of React (Rules of React) and why does violating them break compiler & concurrent guarantees?

#### Answer:
The official **Rules of React** are strict invariants required for Fiber, Concurrent Rendering, and the React Compiler:
1. **Components and Hooks must be pure**: Idempotent with respect to props, state, and context; no side effects during render; props and state are immutable once passed to React.
2. **React calls Components and Hooks**: Never invoke a component as a regular function (`MyComp()`) — always render via JSX (`<MyComp />`) so React owns its Fiber and Hook boundary.
3. **Hooks follow Hook Call Rules**: Only called at top level of components or custom hooks; never mutated or passed around dynamically.

Violating these causes **torn UIs** when renders pause/restart, **broken hook linked lists**, and **wrong memoization** under the React Compiler.

#### Example:
```tsx
// BAD: Calling component as a function attaches its hooks to the parent's Fiber!
// {Header({ title: 'Home' })}

// GOOD: Render as JSX element so React creates a dedicated Fiber boundary
function AppShell() {
  return <Header title="Home" />;
}
```
