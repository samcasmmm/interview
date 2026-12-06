# 🔵 React Interview Preparation — Advanced Level (2–4 Years Experience)

> Comprehensive interview guide covering React Fiber architecture, Render vs Commit phases, Concurrent Rendering & Lanes, Automatic Batching & `flushSync`, `useTransition` & `useDeferredValue`, `useSyncExternalStore`, `useInsertionEffect`, React 19 hooks (`useActionState`, `useFormStatus`, `useOptimistic`, `use()`), Compound Components, Controlled/Uncontrolled hybrid patterns, List Virtualization, Streaming SSR & Suspense Boundaries, Memory Leak prevention, and Performance Engineering.

---

## 📑 Table of Contents

- [Q01. What is React Fiber and why did React replace the legacy Stack Reconciler?](#q01-what-is-react-fiber-and-why-did-react-replace-the-legacy-stack-reconciler)
- [Q02. What happens during React's Render Phase vs Commit Phase, and which one can be interrupted?](#q02-what-happens-during-reacts-render-phase-vs-commit-phase-and-which-one-can-be-interrupted)
- [Q03. How does React's Double Buffering (`current` tree vs `workInProgress` tree) work in Fiber?](#q03-how-does-reacts-double-buffering-current-tree-vs-workinprogress-tree-work-in-fiber)
- [Q04. How do Lanes and Priority Scheduling work in Concurrent React?](#q04-how-do-lanes-and-priority-scheduling-work-in-concurrent-react)
- [Q05. How does Automatic Batching work in React 18+ and when should you use `flushSync`?](#q05-how-does-automatic-batching-work-in-react-18-and-when-should-you-use-flushsync)
- [Q06. How does `useTransition` keep the UI responsive during expensive state updates?](#q06-how-does-usetransition-keep-the-ui-responsive-during-expensive-state-updates)
- [Q07. What is the difference between `useTransition` and `useDeferredValue`, and how do both differ from debouncing?](#q07-what-is-the-difference-between-usetransition-and-usedeferredvalue-and-how-do-both-differ-from-debouncing)
- [Q08. How does `useSyncExternalStore` prevent state tearing in Concurrent Mode?](#q08-how-does-usesyncexternalstore-prevent-state-tearing-in-concurrent-mode)
- [Q09. How do `useEffect`, `useLayoutEffect`, and `useInsertionEffect` compare in execution order?](#q09-how-do-useeffect-uselayouteffect-and-useinsertioneffect-compare-in-execution-order)
- [Q10. How do React 19's `useActionState`, `useFormStatus`, and `useOptimistic` simplify form mutations?](#q10-how-do-react-19s-useactionstate-useformstatus-and-useoptimistic-simplify-form-mutations)
- [Q11. How does the React 19 `use()` API differ from traditional hooks?](#q11-how-does-the-react-19-use-api-differ-from-traditional-hooks)
- [Q12. How do React 19 ref cleanup functions work compared to React 18 ref callbacks?](#q12-how-do-react-19-ref-cleanup-functions-work-compared-to-react-18-ref-callbacks)
- [Q13. How do you design Compound Components with implicit Context state sharing?](#q13-how-do-you-design-compound-components-with-implicit-context-state-sharing)
- [Q14. How do you build a Controlled + Uncontrolled hybrid component (`useControllableState`)?](#q14-how-do-you-build-a-controlled--uncontrolled-hybrid-component-usecontrollablestate)
- [Q15. How do Polymorphic TypeScript components (`as` prop) work with full prop inference?](#q15-how-do-polymorphic-typescript-components-as-prop-work-with-full-prop-inference)
- [Q16. How do you implement List Virtualization (`@tanstack/react-virtual`) for rendering 50,000+ rows smoothly?](#q16-how-do-you-implement-list-virtualization-tanstackreact-virtual-for-rendering-50000-rows-smoothly)
- [Q17. How do React's Reconciliation heuristics ($O(n)$ diffing) work and when does React destroy vs reuse a Fiber node?](#q17-how-does-reacts-reconciliation-heuristics-on-diffing-work-and-when-does-react-destroy-vs-reuse-a-fiber-node)
- [Q18. How do nested `<Suspense>` boundaries and `SuspenseList` / Streaming SSR prevent waterfall loading states?](#q18-how-do-nested-suspense-boundaries-and-suspenselist--streaming-ssr-prevent-waterfall-loading-states)
- [Q19. How does Selective Hydration work in React 18+ when a user clicks an unhydrated component?](#q19-how-does-selective-hydration-work-in-react-18-when-a-user-clicks-an-unhydrated-component)
- [Q20. How do React Server Components (RSC) differ from traditional SSR?](#q20-how-do-react-server-components-rsc-differ-from-traditional-ssr)
- [Q21. What is the "Donut Pattern" for composing Server Components inside Client Components?](#q21-what-is-the-donut-pattern-for-composing-server-components-inside-client-components)
- [Q22. How do you prevent race conditions and out-of-order responses in complex async search or autosave flows?](#q22-how-do-you-prevent-race-conditions-and-out-of-order-responses-in-complex-async-search-or-autosave-flows)
- [Q23. What is the Event Handler Callback Ref / `useEffectEvent` pattern for avoiding unnecessary `useEffect` restarts?](#q23-what-is-the-event-handler-callback-ref--useeffectevent-pattern-for-avoiding-unnecessary-useeffect-restarts)
- [Q24. How do you implement a safe WebSocket subscription manager in React with automatic reconnection?](#q24-how-do-you-implement-a-safe-websocket-subscription-manager-in-react-with-automatic-reconnection)
- [Q25. How do you diagnose and fix Memory Leaks in long-lived React SPAs?](#q25-how-do-you-diagnose-and-fix-memory-leaks-in-long-lived-react-spas)
- [Q26. How do you prevent Layout Thrashing (Forced Synchronous Reflow) in React animations and DOM measurements?](#q26-how-do-you-prevent-layout-thrashing-forced-synchronous-reflow-in-react-animations-and-dom-measurements)
- [Q27. How do you offload heavy CPU computation (CSV parsing, image processing, crypto) from React using Web Workers?](#q27-how-do-you-offload-heavy-cpu-computation-csv-parsing-image-processing-crypto-using-web-workers)
- [Q28. How do you structure a scalable React codebase using Feature-Sliced / Domain-Driven modules?](#q28-how-do-you-structure-a-scalable-react-codebase-using-feature-sliced--domain-driven-modules)
- [Q29. How do you enforce strict architectural boundaries and circular-dependency checks in large React repos?](#q29-how-do-you-enforce-strict-architectural-boundaries-and-circular-dependency-checks-in-large-react-repos)
- [Q30. How do you implement Role-Based Access Control (RBAC) and protected route guards cleanly in React?](#q30-how-do-you-implement-role-based-access-control-rbac-and-protected-route-guards-cleanly-in-react)
- [Q31. How do you handle global Undo / Redo state history efficiently in React editors or canvases?](#q31-how-do-you-handle-global-undo--redo-state-history-efficiently-in-react-editors-or-canvases)
- [Q32. How do you optimize Interaction to Next Paint (INP) in React applications?](#q32-how-do-you-optimize-interaction-to-next-paint-inp-in-react-applications)
- [Q33. How do you write deterministic integration tests for Suspense, Error Boundaries, and async transitions?](#q33-how-do-you-write-deterministic-integration-tests-for-suspense-error-boundaries-and-async-transitions)
- [Q34. How do you analyze and shrink React production bundle sizes (`rollup-plugin-visualizer`, tree-shaking, barrel-file traps)?](#q34-how-do-you-analyze-and-shrink-react-production-bundle-sizes-rollup-plugin-visualizer-tree-shaking-barrel-file-traps)

---

### Q01. What is React Fiber and why did React replace the legacy Stack Reconciler?

#### Answer:
The legacy **Stack Reconciler** (React $\le 15$) traversed the component tree recursively using the JavaScript call stack. Once reconciliation started, it **could not pause or yield** until the entire tree finished rendering — blocking user input, animations, and browser painting for tens or hundreds of milliseconds on large trees.

**React Fiber** (React 16+) re-implemented each component unit of work as a heap-allocated JavaScript object (**Fiber node**) linked via pointers (`child`, `sibling`, `return`). Because work is represented as a linked tree on the heap rather than recursive JS stack frames, React's Scheduler can **pause, abort, prioritize, or resume** rendering work in small ~5ms slices across animation frames.

#### Example:
```ts
// Conceptual shape of an internal React Fiber node
interface FiberNode {
  tag: number;           // FunctionComponent, HostComponent ('div'), etc.
  type: unknown;         // Component function or 'div'
  key: string | null;
  stateNode: unknown;    // Real DOM node or component instance
  return: FiberNode | null;  // Parent fiber
  child: FiberNode | null;   // First child fiber
  sibling: FiberNode | null; // Next sibling fiber
  memoizedState: unknown;    // Head of Hooks linked list
  lanes: number;             // Bitmask of pending update priorities
  alternate: FiberNode | null; // Counterpart in current / workInProgress tree
}
```

---

### Q02. What happens during React's Render Phase vs Commit Phase, and which one can be interrupted?

#### Answer:
1. **Render Phase (Pure, Interruptible)**:
   - React calls component functions, executes hooks (`useMemo`, `useState` updaters), and diffs the new elements against the `current` Fiber tree to produce a `workInProgress` Fiber tree tagged with effect flags (`Placement`, `Update`, `Deletion`).
   - Can be **paused, restarted, or discarded** in Concurrent Mode (which is why render must remain pure and side-effect free).
2. **Commit Phase (Synchronous, Uninterruptible)**:
   - Runs in three sub-phases once the work-in-progress tree is complete:
     1. *Before Mutation*: Reads DOM snapshot (`getSnapshotBeforeUpdate`).
     2. *Mutation*: Applies all DOM insertions, updates, and deletions atomically, and executes `useInsertionEffect` / `useLayoutEffect` cleanups.
     3. *Layout*: Updates refs and runs `useLayoutEffect` synchronously before browser paint.
   - Afterwards, React schedules `useEffect` asynchronously after the browser paints.

#### Example:
```tsx
function PhaseDemo({ value }: { value: number }) {
  // 1. Render phase: may run multiple times if interrupted or under StrictMode
  const doubled = value * 2;

  // 2. Commit phase (Layout): synchronous before browser paint
  useLayoutEffect(() => {
    // Safe to measure DOM here
  }, [doubled]);

  // 3. Post-paint passive effect
  useEffect(() => {
    // Runs asynchronously after user sees painted frame
  }, [doubled]);

  return <span>{doubled}</span>;
}
```

---

### Q03. How does React's Double Buffering (`current` tree vs `workInProgress` tree) work in Fiber?

#### Answer:
React maintains **two Fiber trees** at runtime linked via the `.alternate` pointer:
- **`current` tree**: Represents what is currently rendered on screen.
- **`workInProgress` tree**: Built off-screen during the Render Phase by cloning/reusing nodes from `current.alternate`.
When the Commit Phase finishes mutating the DOM, React simply **swaps a single pointer** (`root.current = finishedWork`), turning the `workInProgress` tree into the new `current` tree with zero mid-render UI tearing.

#### Example:
```text
Before Commit:
  FiberRoot.current ──▶ [Current Tree] ◀──alternate──▶ [WorkInProgress Tree]

After Commit (atomic pointer swap):
  FiberRoot.current ──▶ [WorkInProgress Tree (now Current)]
```

---

### Q04. How do Lanes and Priority Scheduling work in Concurrent React?

#### Answer:
Instead of a single scalar priority, React 18/19 uses a **31-bit bitmask called Lanes** (`SyncLane`, `InputContinuousLane`, `DefaultLane`, `TransitionLane`, `IdleLane`):
- Bitmasks allow React to group multiple updates into batches (`mergeLanes`), check intersections in $O(1)$ bitwise operations, and **preempt** low-priority `TransitionLane` renders when a high-priority `SyncLane` user click arrives.
- Once the urgent click commits, React resumes or restarts the interrupted transition render against the updated state, preventing **starvation** by promoting aged lanes over time.

#### Example:
```tsx
// Urgent typing updates InputContinuous/SyncLane; filtering runs on TransitionLane
function SearchableList({ items }: { items: string[] }) {
  const [input, setInput] = useState('');
  const [filter, setFilter] = useState('');
  const [isPending, startTransition] = useTransition();

  const onChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const next = e.target.value;
    setInput(next); // High-priority lane: updates input box immediately
    startTransition(() => setFilter(next)); // TransitionLane: interruptible
  };

  return (
    <div>
      <input value={input} onChange={onChange} />
      {isPending && <span>Updating...</span>}
      <HeavyList items={items} filter={filter} />
    </div>
  );
}
```

---

### Q05. How does Automatic Batching work in React 18+ and when should you use `flushSync`?

#### Answer:
- **React 17**: Only batched `setState` calls inside synchronous React event handlers; updates inside `setTimeout`, `Promise.then()`, or native `addEventListener` caused separate re-renders per `setState`.
- **React 18+ (`createRoot`)**: Automatically batches **all** state updates regardless of origin (Promises, timeouts, native events) into a single re-render per tick.
- **`flushSync`**: Opt-out escape hatch from `react-dom` that forces React to flush DOM mutations synchronously inside the callback—useful right before reading DOM scroll position or triggering imperative measurements after adding an item.

#### Example:
```tsx
import { useRef, useState } from 'react';
import { flushSync } from 'react-dom';

export function ChatLog() {
  const [messages, setMessages] = useState<string[]>([]);
  const listRef = useRef<HTMLUListElement>(null);

  const appendAndScroll = (msg: string) => {
    // Forces DOM update synchronously so scrollHeight includes the new <li>
    flushSync(() => {
      setMessages((prev) => [...prev, msg]);
    });
    listRef.current?.lastElementChild?.scrollIntoView({ behavior: 'smooth' });
  };

  return (
    <div>
      <button onClick={() => appendAndScroll('Hello')}>Send</button>
      <ul ref={listRef}>{messages.map((m, i) => <li key={i}>{m}</li>)}</ul>
    </div>
  );
}
```

---

### Q06. How does `useTransition` keep the UI responsive during expensive state updates?

#### Answer:
`const [isPending, startTransition] = useTransition()` marks state updates wrapped inside `startTransition(...)` as **non-urgent transitions**. React renders them in the background on a low-priority lane, yielding every ~5ms so urgent user interactions (clicks, typing, hover) remain smooth. In **React 19**, `startTransition` also supports `async` functions (Async Transitions), keeping `isPending` `true` until the async action completes.

#### Example:
```tsx
import { useState, useTransition } from 'react';

export function TabSwitcher() {
  const [tab, setTab] = useState<'overview' | 'logs'>('overview');
  const [isPending, startTransition] = useTransition();

  const selectTab = (next: 'overview' | 'logs') => {
    startTransition(() => {
      setTab(next); // Can be interrupted if user clicks back to 'overview'
    });
  };

  return (
    <div>
      <button onClick={() => selectTab('overview')}>Overview</button>
      <button onClick={() => selectTab('logs')} aria-busy={isPending}>
        Logs {isPending ? '(Loading...)' : ''}
      </button>
      {tab === 'overview' ? <Overview /> : <SlowTenThousandLogs />}
    </div>
  );
}
```

---

### Q07. What is the difference between `useTransition` and `useDeferredValue`, and how do both differ from debouncing?

#### Answer:
- **`useTransition`**: Wraps the **state setter** you control (`startTransition(() => setFilter(q))`) and gives you an `isPending` boolean.
- **`useDeferredValue(value)`**: Wraps a **received value or prop** (e.g., when you don't own the setter) and returns a lagging copy that updates in a background transition after urgent renders commit.
- **Vs Debouncing**: Debouncing adds a **fixed artificial wait** (e.g., 300ms) even on a fast laptop. Transitions start **immediately** after the urgent paint and automatically adapt to the user's CPU speed, yielding only when newer input arrives.

#### Example:
```tsx
import { memo, useDeferredValue, useState } from 'react';

const Results = memo(function Results({ query }: { query: string }) {
  // Expensive filtering work
  const rows = Array.from({ length: 5000 }, (_, i) => `Item ${i} - ${query}`);
  return <ul>{rows.slice(0, 50).map((r) => <li key={r}>{r}</li>)}</ul>;
});

export function DeferredSearch() {
  const [query, setQuery] = useState('');
  const deferredQuery = useDeferredValue(query);
  const isStale = query !== deferredQuery;

  return (
    <div>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <div style={{ opacity: isStale ? 0.6 : 1 }}>
        <Results query={deferredQuery} />
      </div>
    </div>
  );
}
```

---

### Q08. How does `useSyncExternalStore` prevent state tearing in Concurrent Mode?

#### Answer:
**Tearing** happens when an external mutable store (outside React state, such as `window.innerWidth` or a vanilla Redux/Zustand store) changes *mid-render* while Concurrent React pauses and resumes rendering — causing Component A at the top of the tree to show the old value and Component B at the bottom to show the new value.
`useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot?)` guarantees consistency by forcing a synchronous re-render if the snapshot changed between render start and commit.

#### Example:
```tsx
import { useSyncExternalStore } from 'react';

function subscribe(callback: () => void) {
  window.addEventListener('online', callback);
  window.addEventListener('offline', callback);
  return () => {
    window.removeEventListener('online', callback);
    window.removeEventListener('offline', callback);
  };
}

export function useOnlineStatus(): boolean {
  return useSyncExternalStore(
    subscribe,
    () => navigator.onLine, // Client snapshot
    () => true              // SSR server snapshot
  );
}
```

---

### Q09. How do `useEffect`, `useLayoutEffect`, and `useInsertionEffect` compare in execution order?

#### Answer:
Execution order after React updates the DOM:
1. **`useInsertionEffect`** (React 18+): Fires *before* any DOM mutations are finalized and before refs attach. Designed exclusively for **CSS-in-JS libraries** (Emotion, styled-components) to inject `<style>` tags before layout measurements happen.
2. **`useLayoutEffect`**: Fires *after* DOM mutations and ref updates, **synchronously before** browser paint.
3. **`useEffect`**: Fires *asynchronously after* the browser paints pixels to screen.

#### Example:
```tsx
import { useEffect, useInsertionEffect, useLayoutEffect } from 'react';

// Order logged on mount:
// 1. useInsertionEffect -> 2. useLayoutEffect -> (Browser Paint) -> 3. useEffect
export function EffectOrderDemo() {
  useInsertionEffect(() => {
    // Inject dynamic <style> rule before layout reads happen
  }, []);

  useLayoutEffect(() => {
    // Read DOM bounding boxes cleanly
  }, []);

  useEffect(() => {
    // Subscribe to events or fetch non-blocking data
  }, []);

  return <div>Check lifecycle order</div>;
}
```

---

### Q10. How do React 19's `useActionState`, `useFormStatus`, and `useOptimistic` simplify form mutations?

#### Answer:
React 19 formalizes async **Actions** directly into form primitives:
- **`useActionState(actionFn, initialState)`**: Manages `[state, formAction, isPending]` for async form submissions without manual `isLoading`/`error` boilerplate.
- **`useFormStatus()`** (from `react-dom`): Reads `{ pending, data, method }` from the nearest parent `<form>` inside nested submit buttons without prop drilling.
- **`useOptimistic(state, updateFn)`**: Temporarily overlays an optimistic value during a pending async transition and automatically reverts/settles once the transition finishes.

#### Example:
```tsx
import { useActionState, useOptimistic } from 'react';
import { useFormStatus } from 'react-dom';

function SubmitButton() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? 'Saving...' : 'Add Comment'}</button>;
}

export function CommentBox({ comments, saveComment }: {
  comments: string[];
  saveComment: (text: string) => Promise<string[]>;
}) {
  const [optimisticComments, addOptimistic] = useOptimistic(
    comments,
    (current, newText: string) => [...current, `${newText} (sending...)`]
  );

  const [error, formAction] = useActionState(async (_prev: string | null, formData: FormData) => {
    const text = String(formData.get('comment') ?? '').trim();
    if (!text) return 'Comment cannot be empty';
    addOptimistic(text);
    await saveComment(text);
    return null;
  }, null);

  return (
    <form action={formAction}>
      <ul>{optimisticComments.map((c, i) => <li key={i}>{c}</li>)}</ul>
      <input name="comment" />
      <SubmitButton />
      {error && <p role="alert">{error}</p>}
    </form>
  );
}
```

---

### Q11. How does the React 19 `use()` API differ from traditional hooks?

#### Answer:
Unlike `useState` or `useEffect`, **`use(resource)` is not bound by the top-level Rules of Hooks**: you can call `use(Promise)` or `use(Context)` **conditionally inside `if` blocks and loops**.
- When passed a `Promise`, `use()` suspends the component until the Promise resolves (triggering the nearest `<Suspense>` fallback) and rejects to the nearest `<ErrorBoundary>` on failure.
- Remember not to create a new Promise directly inside a Client Component render — pass a cached/server-created Promise down as a prop.

#### Example:
```tsx
import { Suspense, use } from 'react';

function UserDetails({ userPromise }: { userPromise: Promise<{ name: string }> }) {
  const user = use(userPromise); // Suspends until resolved
  return <h3>{user.name}</h3>;
}

export function ConditionalContextAndData({
  showUser,
  userPromise,
}: {
  showUser: boolean;
  userPromise: Promise<{ name: string }>;
}) {
  if (!showUser) return null;
  return (
    <Suspense fallback={<p>Loading user...</p>}>
      <UserDetails userPromise={userPromise} />
    </Suspense>
  );
}
```

---

### Q12. How do React 19 ref cleanup functions work compared to React 18 ref callbacks?

#### Answer:
In React 18, a callback `ref={(node) => { ... }}` was invoked with `null` on unmount, forcing developers to track the previous node manually if they wanted to clean up observers or event listeners.
In **React 19**, ref callbacks can **return a cleanup function** (just like `useEffect`). React calls that cleanup automatically when the element unmounts or the ref changes, and no longer calls the ref callback with `null` when a cleanup function is returned.

#### Example:
```tsx
// React 19 ref callback returning a cleanup function
export function AutoMeasuredBox() {
  return (
    <div
      ref={(node) => {
        if (!node) return;
        const observer = new ResizeObserver((entries) => {
          console.log('Width:', entries[0].contentRect.width);
        });
        observer.observe(node);

        return () => observer.disconnect(); // Runs automatically on unmount!
      }}
    >
      Resizable Content
    </div>
  );
}
```

---

### Q13. How do you design Compound Components with implicit Context state sharing?

#### Answer:
The **Compound Component pattern** (used by Radix UI, Headless UI, Reach UI) splits a complex widget (`<Tabs>`, `<Tabs.List>`, `<Tabs.Tab>`, `<Tabs.Panel>`) into composable subcomponents that share state implicitly through a private React Context. Consumers can reorder markup, insert dividers, or style parts freely without brittle prop explosion.

#### Example:
```tsx
import { createContext, useContext, useState, type ReactNode } from 'react';

const TabsCtx = createContext<{ active: string; setActive: (id: string) => void } | null>(null);

export function Tabs({ defaultValue, children }: { defaultValue: string; children: ReactNode }) {
  const [active, setActive] = useState(defaultValue);
  return <TabsCtx.Provider value={{ active, setActive }}>{children}</TabsCtx.Provider>;
}

Tabs.Tab = function Tab({ id, children }: { id: string; children: ReactNode }) {
  const ctx = useContext(TabsCtx);
  if (!ctx) throw new Error('Tabs.Tab must be inside <Tabs>');
  return (
    <button aria-selected={ctx.active === id} onClick={() => ctx.setActive(id)}>
      {children}
    </button>
  );
};

Tabs.Panel = function Panel({ id, children }: { id: string; children: ReactNode }) {
  const ctx = useContext(TabsCtx);
  if (!ctx || ctx.active !== id) return null;
  return <div role="tabpanel">{children}</div>;
};
```

---

### Q14. How do you build a Controlled + Uncontrolled hybrid component (`useControllableState`)?

#### Answer:
Design system components (like `<Accordion>` or `<Dialog>`) should support **both** uncontrolled usage (`defaultOpen={true}`) and controlled usage (`open={isOpen} onOpenChange={setIsOpen}`). A `useControllableState` hook detects `value !== undefined` to decide whether to read from props or internal state, calling `onChange` in both modes.

#### Example:
```tsx
import { useCallback, useState } from 'react';

export function useControllableState<T>({
  value,
  defaultValue,
  onChange,
}: {
  value?: T;
  defaultValue: T;
  onChange?: (next: T) => void;
}) {
  const [internal, setInternal] = useState<T>(defaultValue);
  const isControlled = value !== undefined;
  const current = isControlled ? value : internal;

  const setValue = useCallback(
    (next: T) => {
      if (!isControlled) setInternal(next);
      onChange?.(next);
    },
    [isControlled, onChange]
  );

  return [current, setValue] as const;
}
```

---

### Q15. How do Polymorphic TypeScript components (`as` prop) work with full prop inference?

#### Answer:
A polymorphic component lets callers render `<Button as="a" href="/docs">` or `<Button as={Link} to="/docs">` while preserving **full TypeScript autocomplete and validation** for whichever element type was passed in `as`. Achieved with a generic `<E extends ElementType = 'button'>` and `Omit<ComponentPropsWithoutRef<E>, keyof OwnProps>`.

#### Example:
```tsx
import type { ComponentPropsWithoutRef, ElementType, ReactNode } from 'react';

type PolymorphicProps<E extends ElementType, OwnProps> = OwnProps & {
  as?: E;
  children?: ReactNode;
} & Omit<ComponentPropsWithoutRef<E>, keyof OwnProps | 'as'>;

export function Text<E extends ElementType = 'span'>({
  as,
  size = 'md',
  ...props
}: PolymorphicProps<E, { size?: 'sm' | 'md' | 'lg' }>) {
  const Component = as ?? 'span';
  return <Component data-size={size} {...props} />;
}

// Type-checked: `href` is valid only when `as="a"`
const link = <Text as="a" href="/home" size="lg">Home</Text>;
```

---

### Q16. How do you implement List Virtualization (`@tanstack/react-virtual`) for rendering 50,000+ rows smoothly?

#### Answer:
Rendering 50,000 DOM nodes exhausts browser memory and stalls layout/paint. **Windowing / Virtualization** measures the scroll container viewport and renders **only the ~15–25 visible rows** (plus a small `overscan` buffer), positioning them via CSS `translateY` inside a container sized to the total virtual height.

#### Example:
```tsx
import { useRef } from 'react';
import { useVirtualizer } from '@tanstack/react-virtual';

export function VirtualLogViewer({ rows }: { rows: string[] }) {
  const parentRef = useRef<HTMLDivElement>(null);

  const rowVirtualizer = useVirtualizer({
    count: rows.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 36,
    overscan: 5,
  });

  return (
    <div ref={parentRef} style={{ height: 400, overflow: 'auto' }}>
      <div style={{ height: rowVirtualizer.getTotalSize(), position: 'relative' }}>
        {rowVirtualizer.getVirtualItems().map((vItem) => (
          <div
            key={vItem.key}
            style={{
              position: 'absolute',
              top: 0,
              left: 0,
              width: '100%',
              height: vItem.size,
              transform: `translateY(${vItem.start}px)`,
            }}
          >
            {rows[vItem.index]}
          </div>
        ))}
      </div>
    </div>
  );
}
```

---

### Q17. How do React's Reconciliation heuristics ($O(n)$ diffing) work and when does React destroy vs reuse a Fiber node?

#### Answer:
General tree diffing is $O(n^3)$, which is too slow for UIs. React achieves **$O(n)$** using two heuristics:
1. **Different element types produce different trees**: Switching `<div><Counter /></div>` to `<span><Counter /></span>` **destroys** the entire `<div>` subtree (unmounting `Counter` and resetting its state) and mounts a new `<span>` subtree.
2. **Same element type + same `key` at the same position**: React **reuses** the Fiber and DOM node, updating only changed attributes/props.

#### Example:
```tsx
// Changing component identity inside render destroys state every single render!
function BadParent() {
  // ANTI-PATTERN: Component defined inside another component gets a brand-new function reference each render!
  function InnerInput() {
    return <input />;
  }
  return <InnerInput />; // Unmounts & loses focus on every BadParent render!
}
```

---

### Q18. How do nested `<Suspense>` boundaries and Streaming SSR prevent waterfall loading states?

#### Answer:
With React 18+ `renderToPipeableStream`, slow server data no longer blocks the whole page:
- Placing `<Suspense fallback={<Skeleton />}>` around independent slow sections (e.g., `<Recommendations />` vs `<Reviews />`) lets the shell HTML stream immediately (`onShellReady`).
- As each backend query finishes, React streams inline `<script>` + template HTML chunks that swap out the corresponding fallback in place, eliminating client-side fetch waterfalls.

#### Example:
```tsx
import { Suspense } from 'react';

export function ProductPage() {
  return (
    <main>
      <ProductHeader /> {/* Streams immediately */}
      <div className="grid">
        <Suspense fallback={<p>Loading specs...</p>}>
          <ProductSpecs />
        </Suspense>
        <Suspense fallback={<p>Loading reviews...</p>}>
          <ProductReviews />
        </Suspense>
      </div>
    </main>
  );
}
```

---

### Q19. How does Selective Hydration work in React 18+ when a user clicks an unhydrated component?

#### Answer:
When HTML arrives from Streaming SSR, React hydrates `<Suspense>` subtrees independently without blocking the main thread. If a user clicks inside an **unhydrated** `<Suspense>` boundary (say `<Comments />`) while React is busy hydrating `<Sidebar />`, React records the click event, **re-prioritizes `<Comments />` to hydrate synchronously right away**, and replays the user's click once `<Comments />` finishes hydrating!

#### Example:
```tsx
// Wrapping heavy interactive sections in Suspense unlocks Selective Hydration
export function ArticleLayout() {
  return (
    <>
      <Suspense fallback={<SidebarSkeleton />}>
        <HeavySidebar />
      </Suspense>
      <Suspense fallback={<CommentsSkeleton />}>
        <InteractiveComments /> {/* User click prioritizes hydrating this boundary first */}
      </Suspense>
    </>
  );
}
```

---

### Q20. How do React Server Components (RSC) differ from traditional SSR?

#### Answer:
| Feature | Traditional SSR | React Server Components (RSC) |
| :--- | :--- | :--- |
| **Bundle sent to browser** | Full component JS shipped for hydration | **Zero KB** of Server Component code shipped to browser |
| **Execution lifecycle** | Runs on server for initial HTML, then **also runs on client** | Runs **exclusively on the server** (or at build time) |
| **Data access** | Requires top-level page loaders or API routes | Direct `await db.query(...)` inside any async component |
| **State & Interactivity** | Supported everywhere | Prohibited in RSC; delegated to `'use client'` boundaries |

#### Example:
```tsx
// Server Component (0 KB client JS for `marked` / `db`)
import { db } from '@/lib/db';
import { LikeButton } from './LikeButton'; // 'use client'

export async function PostArticle({ id }: { id: string }) {
  const post = await db.post.findUnique({ where: { id } });
  return (
    <article>
      <h1>{post.title}</h1>
      <LikeButton postId={id} initialLikes={post.likes} />
    </article>
  );
}
```

---

### Q21. What is the "Donut Pattern" for composing Server Components inside Client Components?

#### Answer:
A `'use client'` module **cannot directly import** a Server Component (importing it pulls it into the client bundle and errors if it uses server-only APIs). However, a Client Component **can accept Server-rendered JSX as `children` or another prop** from a parent Server Component — creating a "donut" where the interactive outer shell is Client-rendered and the inner hole stays Server-rendered!

#### Example:
```tsx
// ExpandableShell.tsx ('use client')
'use client';
import { useState, type ReactNode } from 'react';

export function ExpandableShell({ children }: { children: ReactNode }) {
  const [open, setOpen] = useState(true);
  return (
    <section>
      <button onClick={() => setOpen((o) => !o)}>Toggle</button>
      {open && <div>{children}</div>}
    </section>
  );
}

// Page.tsx (Server Component)
export default function Page() {
  return (
    <ExpandableShell>
      <ServerOnlyAuditTable /> {/* Runs purely on the server! */}
    </ExpandableShell>
  );
}
```

---

### Q22. How do you prevent race conditions and out-of-order responses in complex async search or autosave flows?

#### Answer:
When Request #1 (`"re"`) takes 800ms and Request #2 (`"react"`) takes 100ms, Request #1 resolves **after** Request #2 and overwrites newer results if unguarded.
- **Defenses**:
  1. Pass an `AbortController.signal` to `fetch` and abort previous requests in `useEffect` cleanup or before dispatching a new search.
  2. Track a monotonic `requestIdRef.current++` counter and discard stale responses whose ID no longer matches the latest counter.
  3. Prefer TanStack Query, which cancels or ignores stale queries automatically via `queryKey` changes.

#### Example:
```tsx
function useSafeAsyncSearch() {
  const requestIdRef = useRef(0);
  const [results, setResults] = useState<string[]>([]);

  const search = async (term: string) => {
    const currentId = ++requestIdRef.current;
    const data = await fetch(`/api/search?q=${encodeURIComponent(term)}`).then((r) => r.json());
    if (currentId === requestIdRef.current) {
      setResults(data);
    }
  };

  return { results, search };
}
```

---

### Q23. What is the Event Handler Callback Ref / `useEffectEvent` pattern for avoiding unnecessary `useEffect` restarts?

#### Answer:
Sometimes a `useEffect` connects to an external stream (like WebSocket `roomId`) and calls an `onMessage` callback prop inside the listener. Putting `onMessage` in the dependency array reconnects the socket every time the parent passes an inline arrow function; omitting it triggers a stale closure. Storing `onMessage` in a ref updated via `useLayoutEffect` (or using React's `useEffectEvent`) lets the listener always call the latest callback **without restarting the effect**.

#### Example:
```tsx
import { useEffect, useLayoutEffect, useRef } from 'react';

export function useRoomListener(roomId: string, onMessage: (msg: string) => void) {
  const latestOnMessage = useRef(onMessage);

  useLayoutEffect(() => {
    latestOnMessage.current = onMessage;
  });

  useEffect(() => {
    const ws = new WebSocket(`wss://chat.example.com/${roomId}`);
    ws.onmessage = (ev) => latestOnMessage.current(ev.data);
    return () => ws.close();
  }, [roomId]); // Socket reconnects ONLY when roomId changes
}
```

---

### Q24. How do you implement a safe WebSocket subscription manager in React with automatic reconnection?

#### Answer:
Never open a raw `new WebSocket()` inside individual leaf components — multiple components would open duplicate TCP connections. Maintain a singleton or Provider-managed socket with exponential backoff reconnection, cleanup on unmount (handling StrictMode double-invocation cleanly), and subscriber multiplexing.

#### Example:
```tsx
import { useEffect, useState } from 'react';

export function useReconnectingSocket(url: string) {
  const [lastMessage, setLastMessage] = useState<string | null>(null);

  useEffect(() => {
    let ws: WebSocket | null = null;
    let retryTimer: number;
    let attempt = 0;
    let closedByUser = false;

    const connect = () => {
      ws = new WebSocket(url);
      ws.onopen = () => { attempt = 0; };
      ws.onmessage = (e) => setLastMessage(e.data);
      ws.onclose = () => {
        if (closedByUser) return;
        const delay = Math.min(1000 * 2 ** attempt++, 30_000);
        retryTimer = window.setTimeout(connect, delay);
      };
    };

    connect();
    return () => {
      closedByUser = true;
      clearTimeout(retryTimer);
      ws?.close();
    };
  }, [url]);

  return lastMessage;
}
```

---

### Q25. How do you diagnose and fix Memory Leaks in long-lived React SPAs?

#### Answer:
Common causes in long-lived dashboards/SPAs:
1. Unremoved `window`/`document` event listeners, `setInterval`s, or `IntersectionObserver`s missing cleanup.
2. Closures holding references to huge arrays or detached DOM nodes inside global caches/stores.
3. Unbounded client caches (e.g., TanStack Query `gcTime: Infinity` or manual `Map` caches without eviction).

**Diagnosis**: Chrome DevTools $\rightarrow$ Memory Tab $\rightarrow$ Take Heap Snapshot before opening/closing a heavy route 5 times (using the "Allocation instrumentation on timeline" or comparing Snapshot 1 vs Snapshot 3 for growing `Detached HTMLDivElement` or Fiber nodes).

#### Example:
```tsx
// Prevent detached DOM retention by clearing refs and disconnecting observers
useEffect(() => {
  const controller = new AbortController();
  window.addEventListener('keydown', handleKey, { signal: controller.signal });
  return () => controller.abort(); // Aborts all listeners attached with this signal
}, []);
```

---

### Q26. How do you prevent Layout Thrashing (Forced Synchronous Reflow) in React animations and DOM measurements?

#### Answer:
**Layout Thrashing** occurs when code repeatedly interleaves **DOM reads** (`offsetHeight`, `getBoundingClientRect()`) and **DOM writes** (`element.style.height = ...`) in a loop or across effects, forcing the browser to recalculate layout synchronously on every step.
- **Fix**: Batch all DOM reads together inside `useLayoutEffect` before performing writes, animate using GPU-composited properties (`transform`, `opacity`) instead of `top`/`left`/`width`, and wrap non-React DOM measurements in `requestAnimationFrame`.

#### Example:
```tsx
useLayoutEffect(() => {
  const els = Array.from(document.querySelectorAll<HTMLElement>('.card'));
  // 1. Batch ALL reads first
  const heights = els.map((el) => el.getBoundingClientRect().height);
  const max = Math.max(...heights);

  // 2. Batch ALL writes afterwards (single layout pass)
  els.forEach((el) => {
    el.style.minHeight = `${max}px`;
  });
}, []);
```

---

### Q27. How do you offload heavy CPU computation (CSV parsing, image processing, crypto) from React using Web Workers?

#### Answer:
JavaScript in the browser shares a single main thread with React rendering and user input. Parsing 100k CSV rows or encrypting large blobs freezes the UI (100% INP failure). Offload work to a **Web Worker** (`new Worker(new URL('./worker.ts', import.meta.url), { type: 'module' })`) and terminate it in `useEffect` cleanup.

#### Example:
```tsx
// csv.worker.ts
self.onmessage = (e: MessageEvent<string>) => {
  const rows = e.data.split('\n').map((line) => line.split(','));
  self.postMessage(rows.length);
};

// Component
export function useCsvRowCounter() {
  const [count, setCount] = useState<number | null>(null);

  const countRows = (csvText: string) => {
    const worker = new Worker(new URL('./csv.worker.ts', import.meta.url), { type: 'module' });
    worker.onmessage = (e: MessageEvent<number>) => {
      setCount(e.data);
      worker.terminate();
    };
    worker.postMessage(csvText);
  };

  return { count, countRows };
}
```

---

### Q28. How do you structure a scalable React codebase using Feature-Sliced / Domain-Driven modules?

#### Answer:
Grouping by technical type (`components/`, `hooks/`, `services/`) breaks down past 50+ files because every feature touches 6 folders. Group by **business feature/domain** (`src/features/billing/`, `src/features/auth/`), keeping each feature self-contained with its own components, hooks, API client, and types, while exposing a clean public API (`index.ts`) and sharing pure primitives in `src/shared/`.

#### Example:
```text
src/
├── app/                  # Router, global providers, shell layout
├── features/
│   ├── auth/
│   │   ├── api/          # authApi.ts
│   │   ├── components/   # LoginForm.tsx
│   │   ├── hooks/        # useSession.ts
│   │   └── index.ts      # Explicit public exports
│   └── invoices/
│       ├── components/
│       └── hooks/
└── shared/
    ├── ui/               # Button, Modal, DataTable
    └── lib/              # formatCurrency, date utils
```

---

### Q29. How do you enforce strict architectural boundaries and circular-dependency checks in large React repos?

#### Answer:
Use ESLint plugins (`eslint-plugin-import` with `import/no-cycle` and `import/no-restricted-paths`) or `eslint-plugin-boundaries` in CI so `shared/` cannot import from `features/`, and Feature A cannot reach into private internals of Feature B (only its public `index.ts`).

#### Example:
```js
// eslint.config.mjs snippet using eslint-plugin-import
export default [
  {
    rules: {
      'import/no-cycle': ['error', { maxDepth: 4 }],
      'import/no-restricted-paths': [
        'error',
        {
          zones: [
            { target: './src/shared', from: './src/features' },
            { target: './src/features/auth', from: './src/features/invoices' },
          ],
        },
      ],
    },
  },
];
```

---

### Q30. How do you implement Role-Based Access Control (RBAC) and protected route guards cleanly in React?

#### Answer:
Never rely on client-side RBAC for real security (always enforce authorization on the backend API!). On the frontend, wrap protected routes in a `<RequirePermission>` guard and provide a declarative `<Can perform="invoice:delete">` component for hiding/disabling unauthorized UI controls cleanly while loading states settle.

#### Example:
```tsx
import { Navigate, Outlet } from 'react-router-dom';

type Role = 'admin' | 'editor' | 'viewer';

export function RequireRole({ allowed, userRole }: { allowed: Role[]; userRole: Role | null }) {
  if (!userRole) return <Navigate to="/login" replace />;
  if (!allowed.includes(userRole)) return <Navigate to="/403" replace />;
  return <Outlet />;
}
```

---

### Q31. How do you handle global Undo / Redo state history efficiently in React editors or canvases?

#### Answer:
Maintain `{ past: T[], present: T, future: T[] }` in `useReducer` (bounded to e.g. 50 snapshots so memory does not grow indefinitely). Performing an edit pushes `present` to `past` and clears `future`; `UNDO` pops from `past` and pushes `present` to `future`; `REDO` reverses it. Because state is immutable, structural sharing keeps snapshots lightweight.

#### Example:
```tsx
interface HistoryState<T> {
  past: T[];
  present: T;
  future: T[];
}

type HistoryAction<T> = { type: 'SET'; next: T } | { type: 'UNDO' } | { type: 'REDO' };

function historyReducer<T>(state: HistoryState<T>, action: HistoryAction<T>): HistoryState<T> {
  if (action.type === 'SET') {
    return { past: [...state.past.slice(-49), state.present], present: action.next, future: [] };
  }
  if (action.type === 'UNDO' && state.past.length > 0) {
    const previous = state.past[state.past.length - 1];
    return { past: state.past.slice(0, -1), present: previous, future: [state.present, ...state.future] };
  }
  if (action.type === 'REDO' && state.future.length > 0) {
    const [next, ...rest] = state.future;
    return { past: [...state.past, state.present], present: next, future: rest };
  }
  return state;
}
```

---

### Q32. How do you optimize Interaction to Next Paint (INP) in React applications?

#### Answer:
**INP** measures the latency from a user's click/keypress to the next visual frame painted (target $\le 200\text{ms}$). In React:
1. Wrap heavy post-click state transitions (filtering, tab switching) in `startTransition`.
2. Virtualize huge DOM trees (smaller DOM = faster style/layout recalculation).
3. Avoid synchronous work inside click handlers; yield to the main thread (`scheduler.yield()` / `requestAnimationFrame`) before non-visual analytics or heavy processing.

#### Example:
```tsx
async function handleHeavyAction() {
  // Update immediate visual feedback first
  setIsOpen(true);

  // Yield to allow browser to paint the open state before running analytics/indexing
  if ('scheduler' in window && 'yield' in (window as any).scheduler) {
    await (window as any).scheduler.yield();
  }
  rebuildSearchIndex();
}
```

---

### Q33. How do you write deterministic integration tests for Suspense, Error Boundaries, and async transitions?

#### Answer:
Create controllable Promises (`Promise.withResolvers()` or deferred helpers) in tests so you explicitly assert the `<Suspense>` fallback is visible *before* resolving, and the resolved UI (or `<ErrorBoundary>` fallback on rejection) appears *after* `await findBy...` settles.

#### Example:
```tsx
import { Suspense } from 'react';
import { render, screen } from '@testing-library/react';
import { describe, expect, it } from 'vitest';

it('shows fallback while suspended and renders content on resolve', async () => {
  const { promise, resolve } = Promise.withResolvers<{ name: string }>();

  render(
    <Suspense fallback={<p>Loading...</p>}>
      <AsyncUser userPromise={promise} />
    </Suspense>
  );

  expect(screen.getByText('Loading...')).toBeInTheDocument();
  resolve({ name: 'Grace Hopper' });
  expect(await screen.findByText('Grace Hopper')).toBeInTheDocument();
});
```

---

### Q34. How do you analyze and shrink React production bundle sizes (`rollup-plugin-visualizer`, tree-shaking, barrel-file traps)?

#### Answer:
1. Visualize chunks using `rollup-plugin-visualizer` (Vite) or `@next/bundle-analyzer` (Webpack) to find bloated dependencies (`moment` $\rightarrow$ `date-fns`/`Temporal`, `lodash` $\rightarrow$ `lodash-es`).
2. **Avoid deep barrel file traps** (`import { Icon } from '@/components'`) if your bundler fails to tree-shake re-exports with side effects — import directly or configure `"sideEffects": false` in `package.json`.
3. Split heavy routes, charts, and rich-text editors behind `React.lazy()`.

#### Example:
```ts
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import { visualizer } from 'rollup-plugin-visualizer';

export default defineConfig({
  plugins: [
    react(),
    visualizer({ open: false, filename: 'dist/bundle-stats.html', gzipSize: true }),
  ],
});
```
