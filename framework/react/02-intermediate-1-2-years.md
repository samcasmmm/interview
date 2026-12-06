# 🟡 React Interview Preparation — Intermediate Level (1–2 Years Experience)

> Comprehensive interview guide covering `useReducer`, `useMemo`, `useCallback`, `React.memo`, Custom Hooks, Stale Closures, Derived State anti-patterns, Error Boundaries, Code Splitting (`React.lazy` & `Suspense`), State Management (Context + Reducer vs Zustand vs Redux Toolkit), Data Fetching (TanStack Query), Forms (`react-hook-form` + `zod`), Testing (Vitest + React Testing Library), and Accessibility.

---

## 📑 Table of Contents

- [Q01. When should you choose `useReducer` over `useState`?](#q01-when-should-you-choose-usereducer-over-usestate)
- [Q02. How do `React.memo`, `useMemo`, and `useCallback` differ, and when do they actually improve performance?](#q02-how-do-reactmemo-usememo-and-usecallback-differ-and-when-do-they-actually-improve-performance)
- [Q03. Why does memoization fail silently when inline objects, arrays, or functions are passed as props?](#q03-why-does-memoization-fail-silently-when-inline-objects-arrays-or-functions-are-passed-as-props)
- [Q04. What are the Rules of Hooks and why does React rely on hook call order?](#q04-what-are-the-rules-of-hooks-and-why-does-react-rely-on-hook-call-order)
- [Q05. What is a stale closure in React hooks and how do you fix it?](#q05-what-is-a-stale-closure-in-react-hooks-and-how-do-you-fix-it)
- [Q06. Why is storing derived state in `useState` + `useEffect` an anti-pattern?](#q06-why-is-storing-derived-state-in-usestate--useeffect-an-anti-pattern)
- [Q07. How do you reset a child component's internal state without `useEffect` using the `key` prop?](#q07-how-do-you-reset-a-child-components-internal-state-without-useeffect-using-the-key-prop)
- [Q08. How do you design reusable Custom Hooks and what conventions should they follow?](#q08-how-do-you-design-reusable-custom-hooks-and-what-conventions-should-they-follow)
- [Q09. How do you implement a `useDebounce` custom hook for search inputs?](#q09-how-do-you-implement-a-usedebounce-custom-hook-for-search-inputs)
- [Q10. How do you implement a `usePrevious` hook or track previous prop values cleanly?](#q10-how-do-you-implement-a-useprevious-hook-or-track-previous-prop-values-cleanly)
- [Q11. Why does React Context cause unnecessary re-renders and how do you optimize Context providers?](#q11-why-does-react-context-cause-unnecessary-re-renders-and-how-do-you-optimize-context-providers)
- [Q12. What are Error Boundaries, why must they be Class Components (or `react-error-boundary`), and what errors do they NOT catch?](#q12-what-are-error-boundaries-why-must-they-be-class-components-or-react-error-boundary-and-what-errors-do-they-not-catch)
- [Q13. How do `React.lazy()` and `<Suspense>` enable route-level and component-level code splitting?](#q13-how-do-reactlazy-and-suspense-enable-route-level-and-component-level-code-splitting)
- [Q14. What is the difference between `useEffect` and `useLayoutEffect`?](#q14-what-is-the-difference-between-useeffect-and-uselayouteffect)
- [Q15. How do you use `forwardRef` (React 18) vs `ref` as a regular prop (React 19) with `useImperativeHandle`?](#q15-how-do-you-use-forwardref-react-18-vs-ref-as-a-regular-prop-react-19-with-useimperativehandle)
- [Q16. How do you compare Zustand, Redux Toolkit, and Context API for client state management?](#q16-how-do-you-compare-zustand-redux-toolkit-and-context-api-for-client-state-management)
- [Q17. Why shouldn't you manage server cache in `useEffect` + Redux when tools like TanStack Query exist?](#q17-why-shouldnt-you-manage-server-cache-in-useeffect--redux-when-tools-like-tanstack-query-exist)
- [Q18. How do Optimistic Updates work in TanStack Query (or React UI) with rollback on failure?](#q18-how-do-optimistic-updates-work-in-tanstack-query-or-react-ui-with-rollback-on-failure)
- [Q19. How do you build scalable, type-safe forms using `react-hook-form` and `zod`?](#q19-how-do-you-build-scalable-type-safe-forms-using-react-hook-form-and-zod)
- [Q20. How do you build an Accessible (`a11y`) Modal or Dropdown in React (focus management, keyboard trap, ARIA)?](#q20-how-do-you-build-an-accessible-a11y-modal-or-dropdown-in-react-focus-management-keyboard-trap-aria)
- [Q21. What is the `useId` hook and why shouldn't you use it for list `key` props?](#q21-what-is-the-useid-hook-and-why-shouldnt-you-use-it-for-list-key-props)
- [Q22. How do you test React components effectively with Vitest / Jest and React Testing Library?](#q22-how-do-you-test-react-components-effectively-with-vitest--jest-and-react-testing-library)
- [Q23. How do you test Custom Hooks and mocked API requests (`MSW`)?](#q23-how-do-you-test-custom-hooks-and-mocked-api-requests-msw)
- [Q24. What triggers a React component to re-render, and does a parent re-render always re-render its children?](#q24-what-triggers-a-react-component-to-re-render-and-does-a-parent-re-render-always-re-render-its-children)
- [Q25. How does the "Move State Down" and "Children as Props" pattern prevent unnecessary re-renders without `React.memo`?](#q25-how-does-the-move-state-down-and-children-as-props-pattern-prevent-unnecessary-re-renders-without-reactmemo)
- [Q26. How do you implement Infinite Scroll cleanly using `IntersectionObserver` in a custom hook?](#q26-how-do-you-implement-infinite-scroll-cleanly-using-intersectionobserver-in-a-custom-hook)
- [Q27. How do you synchronize React state with URL search parameters (`useSearchParams`) for shareable filters?](#q27-how-do-you-synchronize-react-state-with-url-search-parameters-usesearchparams-for-shareable-filters)
- [Q28. How do you handle file uploads with upload progress and cancellation in React?](#q28-how-do-you-handle-file-uploads-with-upload-progress-and-cancellation-in-react)
- [Q29. What is the difference between Client-Side Rendering (CSR), Server-Side Rendering (SSR), and Hydration in React?](#q29-what-is-the-difference-between-client-side-rendering-csr-server-side-rendering-ssr-and-hydration-in-react)
- [Q30. What causes React Hydration Mismatch errors and how do you fix them?](#q30-what-causes-react-hydration-mismatch-errors-and-how-do-you-fix-them)
- [Q31. How do you prevent Cross-Site Scripting (XSS) in React when rendering rich HTML or user links?](#q31-how-do-you-prevent-cross-site-scripting-xss-in-react-when-rendering-rich-html-or-user-links)
- [Q32. How do you handle `localStorage` / `IndexedDB` persistence in React without blocking rendering?](#q32-how-do-you-handle-localstorage--indexeddb-persistence-in-react-without-blocking-rendering)
- [Q33. How do you implement a global Toast / Notification system in React cleanly?](#q33-how-do-you-implement-a-global-toast--notification-system-in-react-cleanly)
- [Q34. How do you profile wasted re-renders using React Developer Tools Profiler?](#q34-how-do-you-profile-wasted-re-renders-using-react-developer-tools-profiler)

---

### Q01. When should you choose `useReducer` over `useState`?

#### Answer:
Use `useReducer(reducer, initialState)` when:
1. Multiple sub-values change together atomically (e.g., `status: 'loading' | 'success' | 'error'`, `data`, `error`), preventing impossible states like `isLoading: true` + `error: 'Failed'`.
2. Next state depends heavily on complex transition rules best expressed as named actions (`FETCH_START`, `FETCH_SUCCESS`).
3. You want to pass a stable `dispatch` function deep down via Context (React guarantees `dispatch` identity never changes across renders).

#### Example:
```tsx
import { useReducer } from 'react';

type State =
  | { status: 'idle'; data: null; error: null }
  | { status: 'loading'; data: null; error: null }
  | { status: 'success'; data: string[]; error: null }
  | { status: 'error'; data: null; error: string };

type Action =
  | { type: 'FETCH_START' }
  | { type: 'FETCH_SUCCESS'; payload: string[] }
  | { type: 'FETCH_ERROR'; error: string };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case 'FETCH_START':
      return { status: 'loading', data: null, error: null };
    case 'FETCH_SUCCESS':
      return { status: 'success', data: action.payload, error: null };
    case 'FETCH_ERROR':
      return { status: 'error', data: null, error: action.error };
    default:
      return state;
  }
}

export function DataPanel() {
  const [state, dispatch] = useReducer(reducer, { status: 'idle', data: null, error: null });
  return <button onClick={() => dispatch({ type: 'FETCH_START' })}>{state.status}</button>;
}
```

---

### Q02. How do `React.memo`, `useMemo`, and `useCallback` differ, and when do they actually improve performance?

#### Answer:
- **`React.memo(Component)`**: Higher-order component that skips re-rendering a child when its parent re-renders, provided all props pass shallow `Object.is` comparison.
- **`useMemo(() => value, deps)`**: Caches the **return value** of an expensive calculation (or preserves object/array referential equality) across renders until dependencies change.
- **`useCallback(fn, deps)`**: Caches the **function reference** itself across renders (`useCallback(fn, deps)` is equivalent to `useMemo(() => fn, deps)`).

**When NOT to use them**: Wrapping cheap arithmetic or components that receive new children/props on every render adds memory and comparison overhead for zero benefit. Use them for genuinely expensive computations, large subtrees wrapped in `React.memo`, or values placed in `useEffect` dependencies.

#### Example:
```tsx
import { memo, useCallback, useMemo, useState } from 'react';

const ExpensiveRow = memo(function ExpensiveRow({
  item,
  onSelect,
}: {
  item: { id: number; name: string };
  onSelect: (id: number) => void;
}) {
  return <li onClick={() => onSelect(item.id)}>{item.name}</li>;
});

export function FilterableTable({ items }: { items: { id: number; name: string }[] }) {
  const [query, setQuery] = useState('');
  const [selectedId, setSelectedId] = useState<number | null>(null);

  const filtered = useMemo(
    () => items.filter((i) => i.name.toLowerCase().includes(query.toLowerCase())),
    [items, query]
  );

  // Without useCallback, a new function breaks ExpensiveRow's React.memo check
  const handleSelect = useCallback((id: number) => {
    setSelectedId(id);
  }, []);

  return (
    <div>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <p>Selected: {selectedId}</p>
      <ul>{filtered.map((item) => <ExpensiveRow key={item.id} item={item} onSelect={handleSelect} />)}</ul>
    </div>
  );
}
```

---

### Q03. Why does memoization fail silently when inline objects, arrays, or functions are passed as props?

#### Answer:
`React.memo` compares props using **shallow reference equality (`Object.is`)**. In JavaScript, `{ a: 1 } === { a: 1 }` and `() => {} === () => {}` evaluate to `false` because each render allocates a new object/function in memory. Even a single un-memoized inline prop (`style={{ color: 'red' }}` or `onClick={() => ...}`) invalidates `React.memo` on every parent render.

#### Example:
```tsx
// BROKEN MEMOIZATION:
// `config={{ pageSize: 20 }}` creates a new object reference on every parent render,
// defeating `memo(DataGrid)`.
function Parent({ items }: { items: string[] }) {
  const [open, setOpen] = useState(false);

  // FIX: Hoist static objects outside the component or memoize dynamic ones
  const gridConfig = useMemo(() => ({ pageSize: 20 }), []);

  return (
    <>
      <button onClick={() => setOpen((o) => !o)}>Toggle</button>
      <MemoizedGrid items={items} config={gridConfig} />
    </>
  );
}
```

---

### Q04. What are the Rules of Hooks and why does React rely on hook call order?

#### Answer:
1. **Only call Hooks at the top level** (never inside `if`, `for`, `while`, or nested functions).
2. **Only call Hooks from React function components or custom hooks**.

**Why**: React does not identify hooks by variable name; it stores hook state in a **singly linked list** on the component's Fiber node indexed strictly by **call order** (`hook #0 -> hook #1 -> hook #2`). Conditional hook calls shift the call order on subsequent renders, causing Hook #2 to read Hook #1's state and crash or silently corrupt state.

#### Example:
```tsx
// BAD: conditional hook breaks linked-list alignment across renders
function BrokenProfile({ isGuest }: { isGuest: boolean }) {
  if (isGuest) return <p>Guest</p>;
  const [name, setName] = useState('Ada'); // Skipped when isGuest=true!
  return <p>{name}</p>;
}

// GOOD: hooks unconditionally at top level; branch in JSX/early return after hooks
function ValidProfile({ isGuest }: { isGuest: boolean }) {
  const [name] = useState('Ada');
  if (isGuest) return <p>Guest</p>;
  return <p>{name}</p>;
}
```

---

### Q05. What is a stale closure in React hooks and how do you fix it?

#### Answer:
A **stale closure** occurs when a callback (inside `useEffect`, `setInterval`, `useCallback`, or an async listener) captures state or prop variables from an **older render** and fails to see newer values because the dependency array omitted them or ran once (`[]`).
- **Fixes**:
  1. Include all referenced values in the dependency array.
  2. Use functional state updates (`setCount(c => c + 1)`) so the callback does not need to close over `count`.
  3. Store mutable latest values (like a callback prop) in a `useRef` updated on commit (or React 19.2 `useEffectEvent` when available).

#### Example:
```tsx
function FixedTimer() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const id = setInterval(() => {
      // BAD: setCount(count + 1) stays stuck at 1 forever because count === 0 in closure
      // GOOD: functional updater always receives latest state without closing over `count`
      setCount((prev) => prev + 1);
    }, 1000);
    return () => clearInterval(id);
  }, []);

  return <p>Seconds: {count}</p>;
}
```

---

### Q06. Why is storing derived state in `useState` + `useEffect` an anti-pattern?

#### Answer:
Copying or computing values from props or existing state inside `useEffect` + `setState` forces **two render passes** on every update (first with stale derived state, then immediately another render after the effect commits), wastes CPU, and risks transient UI flickering or synchronization bugs. Instead, **compute derived values directly during render** (and wrap in `useMemo` only if the computation is genuinely expensive).

#### Example:
```tsx
interface CartItem {
  id: string;
  price: number;
  qty: number;
}

// GOOD: Zero extra state, zero useEffect, always consistent
export function CartSummary({ items }: { items: CartItem[] }) {
  const total = items.reduce((sum, item) => sum + item.price * item.qty, 0);
  const itemCount = items.reduce((sum, item) => sum + item.qty, 0);

  return (
    <p>
      {itemCount} items — ${total.toFixed(2)}
    </p>
  );
}
```

---

### Q07. How do you reset a child component's internal state without `useEffect` using the `key` prop?

#### Answer:
When a detail panel or form switches from User A to User B, writing `useEffect(() => { setDraft(''); }, [userId])` causes an extra render with stale data. Passing `key={userId}` to the child component tells React that different `userId` values represent **distinct component instances**, so React automatically unmounts the old instance (wiping all internal state cleanly) and mounts a fresh one.

#### Example:
```tsx
function ProfileEditor({ userId, initialBio }: { userId: string; initialBio: string }) {
  const [bio, setBio] = useState(initialBio);
  return <textarea value={bio} onChange={(e) => setBio(e.target.value)} />;
}

export function TeamDirectory({ selectedUser }: { selectedUser: { id: string; bio: string } }) {
  // Changing `key` resets ProfileEditor's `bio` state cleanly in a single render
  return <ProfileEditor key={selectedUser.id} userId={selectedUser.id} initialBio={selectedUser.bio} />;
}
```

---

### Q08. How do you design reusable Custom Hooks and what conventions should they follow?

#### Answer:
A **Custom Hook** is a JavaScript function prefixed with `use` that composes built-in React hooks to encapsulate stateful logic (not UI).
- **Conventions**:
  1. Name starts with `use` (enables ESLint `rules-of-hooks` static analysis).
  2. Each component calling the hook receives **isolated** state (hooks share logic, never state).
  3. Return clean tuples `[value, setter]` (for 2 items) or objects `{ data, isLoading, error }` (for 3+ items).

#### Example:
```tsx
import { useEffect, useState } from 'react';

export function useMediaQuery(query: string): boolean {
  const [matches, setMatches] = useState(() =>
    typeof window !== 'undefined' ? window.matchMedia(query).matches : false
  );

  useEffect(() => {
    const media = window.matchMedia(query);
    const onChange = () => setMatches(media.matches);
    onChange();
    media.addEventListener('change', onChange);
    return () => media.removeEventListener('change', onChange);
  }, [query]);

  return matches;
}
```

---

### Q09. How do you implement a `useDebounce` custom hook for search inputs?

#### Answer:
`useDebounce` delays propagating a fast-changing value (like keystrokes in a search box) until the user pauses typing for `delayMs`. Internally it schedules a `setTimeout` in `useEffect` and cancels the pending timer in the cleanup function whenever `value` changes before the delay elapses.

#### Example:
```tsx
import { useEffect, useState } from 'react';

export function useDebounce<T>(value: T, delayMs = 300): T {
  const [debounced, setDebounced] = useState<T>(value);

  useEffect(() => {
    const timer = window.setTimeout(() => setDebounced(value), delayMs);
    return () => clearTimeout(timer);
  }, [value, delayMs]);

  return debounced;
}
```

---

### Q10. How do you implement a `usePrevious` hook or track previous prop values cleanly?

#### Answer:
Because `useEffect` runs **after** commit, updating a `ref.current = value` inside `useEffect` means during the current render `ref.current` still holds the value from the **previous** committed render. Avoid reading or writing `ref.current` directly during render for stateful comparisons unless following React's explicit render-time previous-state pattern.

#### Example:
```tsx
import { useEffect, useRef } from 'react';

export function usePrevious<T>(value: T): T | undefined {
  const ref = useRef<T | undefined>(undefined);

  useEffect(() => {
    ref.current = value;
  }, [value]);

  return ref.current;
}
```

---

### Q11. Why does React Context cause unnecessary re-renders and how do you optimize Context providers?

#### Answer:
Whenever a Context Provider's `value` prop changes reference (`Object.is(prev, next)` is `false`), **every consumer calling `useContext` re-renders**, even if it only reads one field that did not change.
- **Optimizations**:
  1. Memoize the Provider's `value` object with `useMemo`.
  2. **Split Contexts**: Separate frequently changing state (`StateContext`) from stable actions (`DispatchContext`), or split unrelated domains (`AuthContext` vs `ThemeContext`).
  3. Wrap heavy static children in `React.memo` or pass them via `children` prop so the Provider state update does not re-render non-consuming children.

#### Example:
```tsx
import { createContext, useCallback, useContext, useMemo, useState, type ReactNode } from 'react';

const CountStateContext = createContext<number>(0);
const CountActionsContext = createContext<{ increment: () => void } | null>(null);

export function CountProvider({ children }: { children: ReactNode }) {
  const [count, setCount] = useState(0);
  const increment = useCallback(() => setCount((c) => c + 1), []);
  const actions = useMemo(() => ({ increment }), [increment]);

  return (
    <CountActionsContext.Provider value={actions}>
      <CountStateContext.Provider value={count}>{children}</CountStateContext.Provider>
    </CountActionsContext.Provider>
  );
}

// Button only reads CountActionsContext -> NEVER re-renders when `count` increments!
export function IncrementButton() {
  const actions = useContext(CountActionsContext)!;
  return <button onClick={actions.increment}>+1</button>;
}
```

---

### Q12. What are Error Boundaries, why must they be Class Components (or `react-error-boundary`), and what errors do they NOT catch?

#### Answer:
An **Error Boundary** catches JavaScript errors thrown in descendant components during **rendering, lifecycle methods, or constructors** and renders a fallback UI instead of crashing the entire React tree.
- **Why Class Components**: React still requires `static getDerivedStateFromError()` and `componentDidCatch()` lifecycle methods, which have no built-in Hook equivalent (most teams wrap `react-error-boundary` in production).
- **What they do NOT catch**: Event handler errors (use `try/catch`), asynchronous callbacks (`setTimeout`, `Promise` rejections unless thrown into render), SSR errors, and errors thrown inside the Error Boundary itself.

#### Example:
```tsx
import { Component, type ErrorInfo, type ReactNode } from 'react';

interface Props {
  fallback: ReactNode;
  children: ReactNode;
}

interface State {
  hasError: boolean;
}

export class ErrorBoundary extends Component<Props, State> {
  state: State = { hasError: false };

  static getDerivedStateFromError(): State {
    return { hasError: true };
  }

  componentDidCatch(error: Error, info: ErrorInfo) {
    console.error('Uncaught render error:', error, info.componentStack);
  }

  render() {
    return this.state.hasError ? this.props.fallback : this.props.children;
  }
}
```

---

### Q13. How do `React.lazy()` and `<Suspense>` enable route-level and component-level code splitting?

#### Answer:
`React.lazy(() => import('./HeavyChart'))` turns a dynamic ES module `import()` into a renderable React component. Bundlers (Vite, Webpack, Rollup) automatically split that module into a separate JS chunk downloaded only when the component first renders. Wrapping it in `<Suspense fallback={<Spinner />}>` tells React what placeholder UI to display while the chunk is downloading.

#### Example:
```tsx
import { lazy, Suspense } from 'react';

const AnalyticsChart = lazy(() => import('./AnalyticsChart'));

export function ReportsPage() {
  return (
    <section>
      <h2>Revenue Analytics</h2>
      <Suspense fallback={<p>Loading chart...</p>}>
        <AnalyticsChart />
      </Suspense>
    </section>
  );
}
```

---

### Q14. What is the difference between `useEffect` and `useLayoutEffect`?

#### Answer:
| Feature | `useEffect` | `useLayoutEffect` |
| :--- | :--- | :--- |
| **Execution Timing** | **Asynchronous**, *after* browser paints pixels to screen | **Synchronous**, *after* DOM mutations but **before** browser paint |
| **Blocks Painting?** | No | Yes (keep fast!) |
| **Primary Use Case** | Data fetching, logging, subscriptions | Measuring DOM layout (`getBoundingClientRect`), adjusting tooltip coordinates to prevent visual flicker |

#### Example:
```tsx
import { useLayoutEffect, useRef, useState } from 'react';

export function MeasuredTooltip({ text }: { text: string }) {
  const ref = useRef<HTMLDivElement>(null);
  const [height, setHeight] = useState(0);

  // Runs synchronously before browser paint so user never sees a jump from 0px -> real height
  useLayoutEffect(() => {
    if (ref.current) {
      setHeight(ref.current.getBoundingClientRect().height);
    }
  }, [text]);

  return (
    <div ref={ref} data-measured-height={height}>
      {text}
    </div>
  );
}
```

---

### Q15. How do you use `forwardRef` (React 18) vs `ref` as a regular prop (React 19) with `useImperativeHandle`?

#### Answer:
- **React 18**: Custom function components cannot receive `ref` as a normal prop; you must wrap them in `forwardRef((props, ref) => ...)`.
- **React 19+**: `forwardRef` is no longer needed — `ref` is passed directly as a regular prop!
- **`useImperativeHandle(ref, () => ({ ...methods }), deps)`**: Exposes a restricted imperative API (e.g., `focus()`, `reset()`) instead of leaking the raw DOM node.

#### Example:
```tsx
import { useImperativeHandle, useRef, type Ref } from 'react';

export interface SearchBoxHandle {
  focusAndClear: () => void;
}

// React 19 pattern: `ref` accepted directly as a prop (in React 18 wrap with forwardRef)
export function SearchBox({ ref }: { ref?: Ref<SearchBoxHandle> }) {
  const inputRef = useRef<HTMLInputElement>(null);

  useImperativeHandle(ref, () => ({
    focusAndClear: () => {
      if (inputRef.current) {
        inputRef.current.value = '';
        inputRef.current.focus();
      }
    },
  }), []);

  return <input ref={inputRef} placeholder="Search..." />;
}
```

---

### Q16. How do you compare Zustand, Redux Toolkit, and Context API for client state management?

#### Answer:
| Solution | Best For | Subscription Granularity | Boilerplate |
| :--- | :--- | :--- | :--- |
| **Context API** | Low-frequency global values (theme, locale, auth user) | Coarse (all consumers re-render on value change) | Minimal |
| **Zustand** | Medium-to-large apps needing fast, lightweight shared client state | Selector-based (`useStore(s => s.count)`) | Very low |
| **Redux Toolkit (RTK)** | Enterprise apps needing strict predictable state machines, time-travel DevTools, middleware, RTK Query | Selector-based (`useAppSelector`) | Moderate |

#### Example:
```tsx
import { create } from 'zustand';

interface SidebarStore {
  isOpen: boolean;
  toggle: () => void;
}

export const useSidebarStore = create<SidebarStore>((set) => ({
  isOpen: true,
  toggle: () => set((s) => ({ isOpen: !s.isOpen })),
}));

// Only re-renders when `isOpen` flips; components calling `toggle` alone stay idle
export function SidebarHeader() {
  const isOpen = useSidebarStore((s) => s.isOpen);
  return <span>{isOpen ? 'Expanded' : 'Collapsed'}</span>;
}
```

---

### Q17. Why shouldn't you manage server cache in `useEffect` + Redux when tools like TanStack Query exist?

#### Answer:
Server state (API records) is fundamentally different from client UI state: it is owned remotely, can become stale, and requires caching, request deduplication, background refetching, retry with exponential backoff, pagination, and cache invalidation after mutations. Writing all of that manually with `useEffect` + `useState` or Redux thunks introduces race conditions and boilerplate that **TanStack Query (`useQuery` / `useMutation`)** handles declaratively out of the box.

#### Example:
```tsx
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';

export function ProjectsPanel() {
  const queryClient = useQueryClient();

  const { data: projects, isPending, error } = useQuery({
    queryKey: ['projects'],
    queryFn: () => fetch('/api/projects').then((r) => r.json()),
    staleTime: 60_000,
  });

  const createProject = useMutation({
    mutationFn: (name: string) =>
      fetch('/api/projects', { method: 'POST', body: JSON.stringify({ name }) }),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ['projects'] }),
  });

  if (isPending) return <p>Loading...</p>;
  if (error) return <p>Error loading projects</p>;
  return <button onClick={() => createProject.mutate('New App')}>Projects: {projects.length}</button>;
}
```

---

### Q18. How do Optimistic Updates work in TanStack Query (or React UI) with rollback on failure?

#### Answer:
An **Optimistic Update** updates the UI immediately when the user performs a mutation (before the network request finishes) so the app feels instantaneous. To stay safe:
1. Cancel outgoing refetches for that query key so they don't overwrite the optimistic state.
2. Snapshot the previous cached data.
3. Apply the optimistic update to the cache.
4. Roll back to the snapshot inside `onError`, and invalidate in `onSettled` to reconcile with server truth.

#### Example:
```tsx
const toggleLike = useMutation({
  mutationFn: (postId: string) => fetch(`/api/posts/${postId}/like`, { method: 'POST' }),
  onMutate: async (postId) => {
    await queryClient.cancelQueries({ queryKey: ['post', postId] });
    const previous = queryClient.getQueryData(['post', postId]);
    queryClient.setQueryData(['post', postId], (old: { likes: number } | undefined) =>
      old ? { ...old, likes: old.likes + 1 } : old
    );
    return { previous };
  },
  onError: (_err, postId, context) => {
    if (context?.previous) {
      queryClient.setQueryData(['post', postId], context.previous);
    }
  },
  onSettled: (_data, _err, postId) => {
    queryClient.invalidateQueries({ queryKey: ['post', postId] });
  },
});
```

---

### Q19. How do you build scalable, type-safe forms using `react-hook-form` and `zod`?

#### Answer:
`react-hook-form` avoids re-rendering the entire form on every keystroke by attaching uncontrolled refs (`register`) and isolating validation/error subscriptions. Pairing it with **`zod`** via `@hookform/resolvers/zod` gives a single schema that generates both runtime validation errors and compile-time TypeScript types (`z.infer<typeof schema>`).

#### Example:
```tsx
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

const signupSchema = z.object({
  email: z.string().email('Enter a valid email'),
  password: z.string().min(8, 'Minimum 8 characters'),
});

type SignupValues = z.infer<typeof signupSchema>;

export function SignupForm() {
  const { register, handleSubmit, formState: { errors, isSubmitting } } = useForm<SignupValues>({
    resolver: zodResolver(signupSchema),
  });

  const onSubmit = async (values: SignupValues) => {
    await fetch('/api/signup', { method: 'POST', body: JSON.stringify(values) });
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)} noValidate>
      <input {...register('email')} aria-invalid={!!errors.email} />
      {errors.email && <p role="alert">{errors.email.message}</p>}

      <input type="password" {...register('password')} />
      {errors.password && <p role="alert">{errors.password.message}</p>}

      <button disabled={isSubmitting}>Create Account</button>
    </form>
  );
}
```

---

### Q20. How do you build an Accessible (`a11y`) Modal or Dropdown in React (focus management, keyboard trap, ARIA)?

#### Answer:
Accessible overlays require:
1. Semantic ARIA roles (`role="dialog"`, `aria-modal="true"`, `aria-labelledby`).
2. **Focus management**: Move focus into the modal on mount and **restore focus** to the trigger button on close.
3. **Keyboard support**: Close on `Escape` and trap `Tab` focus inside the modal (or use native `<dialog>` / headless primitives like Radix UI or React Aria).

#### Example:
```tsx
import { useEffect, useRef } from 'react';

export function AccessibleModal({ isOpen, onClose, title }: { isOpen: boolean; onClose: () => void; title: string }) {
  const closeBtnRef = useRef<HTMLButtonElement>(null);

  useEffect(() => {
    if (!isOpen) return;
    const prevFocus = document.activeElement as HTMLElement | null;
    closeBtnRef.current?.focus();

    const onKeyDown = (e: KeyboardEvent) => {
      if (e.key === 'Escape') onClose();
    };
    window.addEventListener('keydown', onKeyDown);

    return () => {
      window.removeEventListener('keydown', onKeyDown);
      prevFocus?.focus(); // Restore focus back to trigger element
    };
  }, [isOpen, onClose]);

  if (!isOpen) return null;
  return (
    <div role="dialog" aria-modal="true" aria-labelledby="modal-title">
      <h2 id="modal-title">{title}</h2>
      <button ref={closeBtnRef} onClick={onClose}>Close</button>
    </div>
  );
}
```

---

### Q21. What is the `useId` hook and why shouldn't you use it for list `key` props?

#### Answer:
`useId()` (React 18+) generates a **deterministic, globally unique ID string** (e.g., `«r1»`) that matches across SSR HTML and client hydration, solving accessibility wiring like `<label htmlFor={id}>` + `<input id={id}>` when multiple instances of a form field exist on a page.
- **Never use `useId()` for list keys**: Keys must derive from stable domain data (`item.id`), whereas `useId()` generates IDs tied to component tree position.

#### Example:
```tsx
import { useId } from 'react';

export function LabeledInput({ label }: { label: string }) {
  const id = useId();
  return (
    <div>
      <label htmlFor={`${id}-field`}>{label}</label>
      <input id={`${id}-field`} type="text" />
    </div>
  );
}
```

---

### Q22. How do you test React components effectively with Vitest / Jest and React Testing Library?

#### Answer:
React Testing Library (RTL) encourages testing **observable user behavior** rather than internal implementation details (state names or private methods):
1. Query elements by accessibility role/label (`getByRole`, `getByLabelText`) instead of brittle CSS selectors or `testId`s where possible.
2. Simulate realistic user interactions with `@testing-library/user-event` (`await user.click(...)`, `await user.type(...)`).
3. Assert visible DOM outcomes (`toBeInTheDocument()`, `toBeDisabled()`).

#### Example:
```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it } from 'vitest';
import { SubscribeButton } from './SubscribeButton';

describe('SubscribeButton', () => {
  it('toggles label when clicked by the user', async () => {
    const user = userEvent.setup();
    render(<SubscribeButton />);

    const btn = screen.getByRole('button', { name: /subscribe/i });
    await user.click(btn);

    expect(btn).toHaveTextContent('Subscribed');
    expect(btn).toHaveAttribute('aria-pressed', 'true');
  });
});
```

---

### Q23. How do you test Custom Hooks and mocked API requests (`MSW`)?

#### Answer:
- **Custom Hooks**: Use `renderHook` and `act` from `@testing-library/react` to mount a hook inside a test harness component and inspect `result.current`.
- **Network Mocking**: Prefer **MSW (Mock Service Worker)** over mocking `global.fetch` directly so your tests exercise real `fetch` serialization, status codes, and headers at the network boundary.

#### Example:
```tsx
import { renderHook, act } from '@testing-library/react';
import { vi } from 'vitest';
import { useDebounce } from './useDebounce';

it('updates debounced value after delay', () => {
  vi.useFakeTimers();
  const { result, rerender } = renderHook(({ val }) => useDebounce(val, 300), {
    initialProps: { val: 'a' },
  });

  rerender({ val: 'abc' });
  expect(result.current).toBe('a');

  act(() => {
    vi.advanceTimersByTime(300);
  });
  expect(result.current).toBe('abc');
  vi.useRealTimers();
});
```

---

### Q24. What triggers a React component to re-render, and does a parent re-render always re-render its children?

#### Answer:
A component re-renders only when:
1. Its own `useState` / `useReducer` state updates (and fails `Object.is`).
2. Its **parent re-renders** (React recursively re-renders all children by default, *regardless of whether their props changed*, unless the child is wrapped in `React.memo` or passed as an unchanged `children` element).
3. A subscribed `useContext` value changes.

**Note**: Updating a `useRef` or an unsubscribed external variable **never** triggers a re-render.

#### Example:
```tsx
function Child({ label }: { label: string }) {
  console.log('Child rendered'); // Logs whenever Parent re-renders unless memoized!
  return <span>{label}</span>;
}

export function Parent() {
  const [count, setCount] = useState(0);
  return (
    <div>
      <button onClick={() => setCount((c) => c + 1)}>{count}</button>
      <Child label="Static" />
    </div>
  );
}
```

---

### Q25. How does the "Move State Down" and "Children as Props" pattern prevent unnecessary re-renders without `React.memo`?

#### Answer:
- **Move State Down**: Extract the small interactive piece (like a modal open toggle or hover tooltip) into its own component so its `setState` does not re-render heavy siblings.
- **Children as Props**: If a wrapper component owns state (`scrollY`, `theme`), pass heavy JSX as `children` from the parent above. Because the `children` React Element object reference was created in the parent (which didn't re-render), React sees the exact same `children` object reference and **bails out of re-rendering `children`** automatically!

#### Example:
```tsx
function ScrollTracker({ children }: { children: React.ReactNode }) {
  const [scrollY, setScrollY] = useState(0);
  return (
    <div onScroll={(e) => setScrollY(e.currentTarget.scrollTop)}>
      <p>Scroll: {scrollY}</p>
      {children} {/* Reference unchanged across ScrollTracker state updates! */}
    </div>
  );
}

export function Page() {
  return (
    <ScrollTracker>
      <ExpensiveReport /> {/* Does NOT re-render when scrollY updates */}
    </ScrollTracker>
  );
}
```

---

### Q26. How do you implement Infinite Scroll cleanly using `IntersectionObserver` in a custom hook?

#### Answer:
Attach a `ref` to a bottom sentinel `<div>` and observe it with the browser's **`IntersectionObserver`** API instead of firing expensive scroll event listeners on every pixel. Disconnect the observer in the `useEffect` cleanup and guard against duplicate fetches with `hasMore` and `isFetching`.

#### Example:
```tsx
import { useEffect, useRef } from 'react';

export function useInfiniteScroll(onLoadMore: () => void, enabled: boolean) {
  const sentinelRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    if (!enabled || !sentinelRef.current) return;

    const observer = new IntersectionObserver(
      ([entry]) => {
        if (entry.isIntersecting) onLoadMore();
      },
      { rootMargin: '200px' }
    );

    observer.observe(sentinelRef.current);
    return () => observer.disconnect();
  }, [onLoadMore, enabled]);

  return sentinelRef;
}
```

---

### Q27. How do you synchronize React state with URL search parameters (`useSearchParams`) for shareable filters?

#### Answer:
Store filter/sort/pagination state in the URL query string (`?status=active&page=2`) using React Router's `useSearchParams` (or `URLSearchParams`) instead of local `useState`. That makes views bookmarkable, shareable, and resilient to page reloads and browser Back navigation.

#### Example:
```tsx
import { useSearchParams } from 'react-router-dom';

export function ProductFilters() {
  const [searchParams, setSearchParams] = useSearchParams();
  const category = searchParams.get('category') ?? 'all';

  const setCategory = (next: string) => {
    setSearchParams((prev) => {
      const updated = new URLSearchParams(prev);
      if (next === 'all') updated.delete('category');
      else updated.set('category', next);
      updated.set('page', '1');
      return updated;
    });
  };

  return (
    <select value={category} onChange={(e) => setCategory(e.target.value)}>
      <option value="all">All</option>
      <option value="electronics">Electronics</option>
    </select>
  );
}
```

---

### Q28. How do you handle file uploads with upload progress and cancellation in React?

#### Answer:
Native `fetch()` still does not expose reliable upload progress events across all browsers, so **Axios (`onUploadProgress` + `AbortController`)** or `XMLHttpRequest` (`xhr.upload.onprogress`) is used for progress bars alongside `AbortController.abort()` for user cancellation or unmount cleanup.

#### Example:
```tsx
import { useRef, useState } from 'react';

export function FileUploader() {
  const [progress, setProgress] = useState(0);
  const xhrRef = useRef<XMLHttpRequest | null>(null);

  const uploadFile = (file: File) => {
    const xhr = new XMLHttpRequest();
    xhrRef.current = xhr;

    xhr.upload.onprogress = (e) => {
      if (e.lengthComputable) setProgress(Math.round((e.loaded / e.total) * 100));
    };

    const formData = new FormData();
    formData.append('file', file);
    xhr.open('POST', '/api/upload');
    xhr.send(formData);
  };

  return (
    <div>
      <input type="file" onChange={(e) => e.target.files?.[0] && uploadFile(e.target.files[0])} />
      <progress value={progress} max={100} />
      <button onClick={() => xhrRef.current?.abort()}>Cancel</button>
    </div>
  );
}
```

---

### Q29. What is the difference between Client-Side Rendering (CSR), Server-Side Rendering (SSR), and Hydration in React?

#### Answer:
- **CSR**: Server sends an empty HTML shell (`<div id="root"></div>`); browser downloads JS, executes React, fetches data, and builds the DOM.
- **SSR**: Server executes React (`renderToString` / `renderToPipeableStream`) to generate populated HTML immediately for fast First Contentful Paint and SEO.
- **Hydration (`hydrateRoot`)**: On the browser, React traverses the server-rendered DOM, verifies it matches the client VDOM, attaches event listeners, and initializes interactive state without destroying and recreating the DOM nodes.

#### Example:
```tsx
// Client entry for SSR-rendered HTML
import { hydrateRoot } from 'react-dom/client';
import { App } from './App';

hydrateRoot(document.getElementById('root')!, <App />);
```

---

### Q30. What causes React Hydration Mismatch errors and how do you fix them?

#### Answer:
A **Hydration Mismatch** happens when the HTML produced on the server differs from the first client render pass.
- **Common culprits**:
  1. Reading `window`, `localStorage`, or `matchMedia` conditionally during initial render.
  2. Non-deterministic values during render (`Date.now()`, `Math.random()`, `new Date().toLocaleTimeString()` with differing server/client timezones).
  3. Invalid HTML nesting (like `<p><div>...</div></p>` where browser auto-corrects the DOM).
- **Fix**: Keep initial render deterministic across server and client, and defer browser-only reads to `useEffect` (or `useSyncExternalStore` with a server snapshot).

#### Example:
```tsx
function ClientTimestamp({ isoDate }: { isoDate: string }) {
  const [formatted, setFormatted] = useState<string>('');

  // Defer locale-dependent formatting until after hydration
  useEffect(() => {
    setFormatted(new Date(isoDate).toLocaleString());
  }, [isoDate]);

  return <time dateTime={isoDate}>{formatted || isoDate}</time>;
}
```

---

### Q31. How do you prevent Cross-Site Scripting (XSS) in React when rendering rich HTML or user links?

#### Answer:
React automatically escapes all string expressions inside JSX (`{userInput}`), neutralizing `<script>` tags. However, XSS can still occur via:
1. `dangerouslySetInnerHTML={{ __html: html }}` — **Always sanitize** with `DOMPurify.sanitize(html)` first.
2. Unvalidated `href` attributes — An attacker can pass `javascript:alert(1)` into `<a href={userUrl}>`. Always validate URL protocols (`https:` / `http:` / `/`).

#### Example:
```tsx
import DOMPurify from 'dompurify';

export function SafeUserLink({ url, label }: { url: string; label: string }) {
  const isSafeProtocol = /^https?:\/\//i.test(url) || url.startsWith('/');
  return <a href={isSafeProtocol ? url : '#'}>{label}</a>;
}

export function SafeRichText({ rawHtml }: { rawHtml: string }) {
  const clean = DOMPurify.sanitize(rawHtml);
  return <div dangerouslySetInnerHTML={{ __html: clean }} />;
}
```

---

### Q32. How do you handle `localStorage` / `IndexedDB` persistence in React without blocking rendering?

#### Answer:
- For small synchronous `localStorage` settings, initialize state lazily (`useState(() => ...)`) and sync writes in `useEffect` (or `useSyncExternalStore` for cross-tab `storage` events).
- For large datasets (thousands of records, offline-first apps), `localStorage` blocks the main thread and caps at ~5MB; use **IndexedDB** (e.g., via `Dexie.js` and `useLiveQuery`) asynchronously.

#### Example:
```tsx
import { useEffect, useState } from 'react';

export function useLocalStorage<T>(key: string, initialValue: T) {
  const [value, setValue] = useState<T>(() => {
    try {
      const item = window.localStorage.getItem(key);
      return item ? (JSON.parse(item) as T) : initialValue;
    } catch {
      return initialValue;
    }
  });

  useEffect(() => {
    window.localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue] as const;
}
```

---

### Q33. How do you implement a global Toast / Notification system in React cleanly?

#### Answer:
Combine a lightweight external store (or Zustand / Context split into state + dispatch) with a `createPortal` container mounted at `document.body`. Triggering `toast.success('Saved!')` adds an item with a unique ID and auto-dismisses it via `setTimeout`, without coupling business logic to component trees.

#### Example:
```tsx
import { create } from 'zustand';

interface Toast {
  id: string;
  message: string;
}

export const useToastStore = create<{
  toasts: Toast[];
  push: (message: string) => void;
  dismiss: (id: string) => void;
}>((set) => ({
  toasts: [],
  push: (message) => {
    const id = crypto.randomUUID();
    set((s) => ({ toasts: [...s.toasts, { id, message }] }));
    setTimeout(() => set((s) => ({ toasts: s.toasts.filter((t) => t.id !== id) })), 3000);
  },
  dismiss: (id) => set((s) => ({ toasts: s.toasts.filter((t) => t.id !== id) })),
}));
```

---

### Q34. How do you profile wasted re-renders using React Developer Tools Profiler?

#### Answer:
In the **React DevTools Profiler** tab:
1. Enable *"Record why each component rendered while profiling"* in settings.
2. Record a slow interaction (typing, opening a modal, sorting a table).
3. Inspect the **Flamegraph** (wide yellow/orange bars indicate slow renders) and **Ranked** view.
4. Click grayed-out vs colored nodes to verify whether `React.memo` skipped renders or why a component re-rendered (e.g., *"Props changed: (onClick)"* or *"Context changed"*).

#### Example:
```tsx
// Programmatic profiling in tests or production telemetry via <Profiler>
import { Profiler, type ProfilerOnRenderCallback } from 'react';

const onRender: ProfilerOnRenderCallback = (id, phase, actualDuration) => {
  if (actualDuration > 16) {
    console.warn(`[Slow Render] ${id} (${phase}): ${actualDuration.toFixed(2)}ms`);
  }
};

export function ProfiledDashboard({ children }: { children: React.ReactNode }) {
  return (
    <Profiler id="Dashboard" onRender={onRender}>
      {children}
    </Profiler>
  );
}
```
