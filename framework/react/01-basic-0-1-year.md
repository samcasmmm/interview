# 🟢 React Interview Preparation — Basic Level (0–1 Year Experience)

> Comprehensive interview guide covering React core mental model, JSX compilation, Virtual DOM, Components vs Elements, Props & State, Event Handling, Conditional & List Rendering, `useState`, `useEffect` lifecycle & cleanup, Controlled vs Uncontrolled forms, Lifting State Up, Context API basics, `StrictMode`, Fragments, and Portals.

---

## 📑 Table of Contents

- [Q01. What is React and how does declarative UI differ from imperative DOM manipulation?](#q01-what-is-react-and-how-does-declarative-ui-differ-from-imperative-dom-manipulation)
- [Q02. What is JSX and how does it compile to JavaScript?](#q02-what-is-jsx-and-how-does-it-compile-to-javascript)
- [Q03. What is the difference between a React Element and a React Component?](#q03-what-is-the-difference-between-a-react-element-and-a-react-component)
- [Q04. What is the Virtual DOM and how does React use it to update the real DOM?](#q04-what-is-the-virtual-dom-and-how-does-react-use-it-to-update-the-real-dom)
- [Q05. What is the difference between Props and State?](#q05-what-is-the-difference-between-props-and-state)
- [Q06. Why should Props never be mutated inside a component?](#q06-why-should-props-never-be-mutated-inside-a-component)
- [Q07. What is the `children` prop and how is it used for component composition?](#q07-what-is-the-children-prop-and-how-is-it-used-for-component-composition)
- [Q08. How does `useState` work and why must state updates be immutable?](#q08-how-does-usestate-work-and-why-must-state-updates-be-immutable)
- [Q09. Why should you use functional state updates (`setCount(prev => prev + 1)`) instead of passing the state variable directly?](#q09-why-should-you-use-functional-state-updates-setcountprev--prev--1-instead-of-passing-the-state-variable-directly)
- [Q10. What is lazy state initialization in `useState` and when should you use it?](#q10-what-is-lazy-state-initialization-in-usestate-and-when-should-you-use-it)
- [Q11. Why does `console.log(state)` immediately after `setState` print the old value?](#q11-why-does-consolelogstate-immediately-after-setstate-print-the-old-value)
- [Q12. How do you update nested objects and arrays safely in React state?](#q12-how-do-you-update-nested-objects-and-arrays-safely-in-react-state)
- [Q13. How does `useEffect` work and what do the three dependency array forms mean?](#q13-how-does-useeffect-work-and-what-do-the-three-dependency-array-forms-mean)
- [Q14. What is the `useEffect` cleanup function and when does React execute it?](#q14-what-is-the-useeffect-cleanup-function-and-when-does-react-execute-it)
- [Q15. How do you safely fetch data inside `useEffect` and avoid race conditions or memory leaks?](#q15-how-do-you-safely-fetch-data-inside-useeffect-and-avoid-race-conditions-or-memory-leaks)
- [Q16. Why are `key` props required when rendering lists, and why is using array index as `key` often an anti-pattern?](#q16-why-are-key-props-required-when-rendering-lists-and-why-is-using-array-index-as-key-often-an-anti-pattern)
- [Q17. What are the standard ways to implement conditional rendering in JSX, and what is the `0 && <Component />` pitfall?](#q17-what-are-the-standard-ways-to-implement-conditional-rendering-in-jsx-and-what-is-the-0--component--pitfall)
- [Q18. How does React's SyntheticEvent system work and how does event handling differ from HTML DOM events?](#q18-how-does-reacts-syntheticevent-system-work-and-how-does-event-handling-differ-from-html-dom-events)
- [Q19. What is the difference between Controlled and Uncontrolled form components?](#q19-what-is-the-difference-between-controlled-and-uncontrolled-form-components)
- [Q20. What does "Lifting State Up" mean and when should you apply it?](#q20-what-does-lifting-state-up-mean-and-when-should-you-apply-it)
- [Q21. What is Prop Drilling and what problems does it cause in growing component trees?](#q21-what-is-prop-drilling-and-what-problems-does-it-cause-in-growing-component-trees)
- [Q22. How does the Context API (`createContext` and `useContext`) solve prop drilling?](#q22-how-does-the-context-api-createcontext-and-usecontext-solve-prop-drilling)
- [Q23. What are React Fragments (`<></>` and `<React.Fragment>`) and when must you use the explicit syntax?](#q23-what-are-react-fragments--and-reactfragment-and-when-must-you-use-the-explicit-syntax)
- [Q24. What is `<React.StrictMode>` and why does it run components and effects twice in development?](#q24-what-is-reactstrictmode-and-why-does-it-run-components-and-effects-twice-in-development)
- [Q25. What are React Portals (`createPortal`) and why are they ideal for modals and tooltips?](#q25-what-are-react-portals-createportal-and-why-are-they-ideal-for-modals-and-tooltips)
- [Q26. How do `useRef` and DOM refs work for imperative actions like focusing inputs?](#q26-how-do-useref-and-dom-refs-work-for-imperative-actions-like-focusing-inputs)
- [Q27. What is the difference between `useRef` and `useState`?](#q27-what-is-the-difference-between-useref-and-usestate)
- [Q28. What is Unidirectional Data Flow in React and why does it make debugging easier?](#q28-what-is-unidirectional-data-flow-in-react-and-why-does-it-make-debugging-easier)
- [Q29. What makes a React component "pure" and what are side effects during render?](#q29-what-makes-a-react-component-pure-and-what-are-side-effects-during-render)
- [Q30. How do default exports and named exports affect React components, and how do you type component props in TypeScript?](#q30-how-do-default-exports-and-named-exports-affect-react-components-and-how-do-you-type-component-props-in-typescript)
- [Q31. How do you style React components (CSS Modules, Tailwind CSS, inline styles) and dynamically toggle classes?](#q31-how-do-style-react-components-css-modules-tailwind-css-inline-styles-and-dynamically-toggle-classes)
- [Q32. What is the difference between `createRoot` (React 18+) and legacy `ReactDOM.render`?](#q32-what-is-the-difference-between-createroot-react-18-and-legacy-reactdomrender)
- [Q33. How do client-side routers (like React Router) manage navigation without full-page reloads?](#q33-how-do-client-side-routers-like-react-router-manage-navigation-without-full-page-reloads)
- [Q34. What are common beginner React mistakes that cause infinite re-render loops?](#q34-what-are-common-beginner-react-mistakes-that-cause-infinite-re-render-loops)

---

### Q01. What is React and how does declarative UI differ from imperative DOM manipulation?

#### Answer:
**React** is a declarative, component-based JavaScript library for building user interfaces.
- **Imperative UI (Vanilla DOM / jQuery)**: You manually write step-by-step instructions to locate DOM nodes and mutate them (`createElement`, `classList.add`, `innerText = ...`) whenever data changes. As UI complexity grows, keeping every DOM node synchronized with application state becomes error-prone.
- **Declarative UI (React)**: You describe **what** the UI should look like for a given state. When state changes, React re-runs the component function, diffs the resulting element tree against the previous one, and applies the minimal DOM mutations automatically.

#### Example:
```tsx
// Declarative React: UI is a pure function of `isSubscribed`
import { useState } from 'react';

export function SubscribeButton() {
  const [isSubscribed, setIsSubscribed] = useState(false);

  return (
    <button
      onClick={() => setIsSubscribed((prev) => !prev)}
      aria-pressed={isSubscribed}
    >
      {isSubscribed ? 'Subscribed' : 'Subscribe'}
    </button>
  );
}
```

---

### Q02. What is JSX and how does it compile to JavaScript?

#### Answer:
**JSX (JavaScript XML)** is a syntax extension for JavaScript/TypeScript that lets you write HTML-like markup inside component functions. Browsers cannot execute JSX directly; build tools (SWC, Babel, esbuild, TypeScript) transform JSX into function calls:
- **Legacy transform**: `React.createElement(type, props, ...children)` (requires `import React from 'react'` in scope).
- **Modern automatic JSX transform (`react-jsx` since React 17+)**: Compiles to `_jsx(type, { ...props, children })` imported automatically from `react/jsx-runtime`, removing the need to import `React` solely for JSX.

#### Example:
```tsx
// Source JSX
const card = (
  <section className="card">
    <h2>Profile</h2>
  </section>
);

// Compiled output (modern react/jsx-runtime)
import { jsx as _jsx } from 'react/jsx-runtime';

const compiledCard = _jsx('section', {
  className: 'card',
  children: _jsx('h2', { children: 'Profile' }),
});
```

---

### Q03. What is the difference between a React Element and a React Component?

#### Answer:
- **React Component**: A reusable function (or class) that accepts a `props` object and returns React Elements (or `null`, strings, numbers, arrays).
- **React Element**: A lightweight, immutable plain JavaScript object describing what should be rendered (`{ $$typeof: Symbol(react.transitional.element), type, props, key }`). Calling `<Greeting name="Ada" />` creates an element; it does not immediately invoke `Greeting` until React reconciles the tree.

#### Example:
```tsx
interface GreetingProps {
  name: string;
}

// Component: blueprint function
function Greeting({ name }: GreetingProps) {
  return <h1>Hello, {name}</h1>;
}

// Element: plain immutable object descriptor
const element = <Greeting name="Ada" />;
// Roughly: { type: Greeting, props: { name: 'Ada' }, key: null }
```

---

### Q04. What is the Virtual DOM and how does React use it to update the real DOM?

#### Answer:
The **Virtual DOM (VDOM)** is React's lightweight in-memory representation of the UI tree (implemented internally as **Fiber** nodes in React 16+).
1. **Render Phase**: On state/prop updates, React calls components to produce a new element tree and diffs it against the current Fiber tree (**Reconciliation**) to compute the minimal list of changes.
2. **Commit Phase**: React flushes only those computed mutations to the real browser DOM in a single synchronous pass, avoiding unnecessary layout thrashing or full subtree teardown.

#### Example:
```tsx
function StatusBanner({ online }: { online: boolean }) {
  return (
    <div className="banner">
      <span>Server:</span>
      <strong>{online ? 'Online' : 'Offline'}</strong>
    </div>
  );
}
// When `online` flips from true to false, React keeps <div> and <span> untouched
// and updates only the text node inside <strong>.
```

---

### Q05. What is the difference between Props and State?

#### Answer:
| Feature | Props | State |
| :--- | :--- | :--- |
| **Ownership** | Passed in by the parent component | Owned and managed locally inside the component |
| **Mutability** | Strictly **read-only** to the receiving component | Updatable via `useState` setter / `useReducer` dispatch |
| **Trigger** | Parent re-renders with new values | Calling the component's state setter |
| **Analogy** | Function arguments | Local memory across renders |

#### Example:
```tsx
function CounterDisplay({ label, count }: { label: string; count: number }) {
  // `label` and `count` are props: read-only here
  return <p>{label}: {count}</p>;
}

export function CounterWrapper() {
  // `count` is state: owned and updated here
  const [count, setCount] = useState(0);

  return (
    <div>
      <CounterDisplay label="Clicks" count={count} />
      <button onClick={() => setCount((c) => c + 1)}>+1</button>
    </div>
  );
}
```

---

### Q06. Why should Props never be mutated inside a component?

#### Answer:
React expects components to behave like **pure functions with respect to their props**:
1. **Reference equality checks break**: `React.memo`, `useEffect`, and `useMemo` compare references (`Object.is`). Mutating a prop in place keeps the same object reference, so child components or effects fail to detect changes.
2. **Unpredictable parent state**: Because JavaScript objects are passed by reference, mutating `props.user.name = 'X'` silently corrupts data owned by the parent or sibling components.

#### Example:
```tsx
interface User {
  name: string;
}

// BAD: mutates parent's object directly
function BadUserCard({ user }: { user: User }) {
  user.name = user.name.toUpperCase();
  return <p>{user.name}</p>;
}

// GOOD: derive a new value without mutating the prop
function GoodUserCard({ user }: { user: User }) {
  const displayName = user.name.toUpperCase();
  return <p>{displayName}</p>;
}
```

---

### Q07. What is the `children` prop and how is it used for component composition?

#### Answer:
`children` is a special prop automatically populated with whatever JSX is nested between a component's opening and closing tags. It enables **composition** (building flexible wrappers like layouts, cards, modals, and providers) without hardcoding inner markup or creating rigid inheritance hierarchies.

#### Example:
```tsx
import type { ReactNode } from 'react';

interface CardProps {
  title: string;
  children: ReactNode;
}

function Card({ title, children }: CardProps) {
  return (
    <article className="rounded border p-4">
      <h3 className="font-semibold">{title}</h3>
      <div className="mt-2">{children}</div>
    </article>
  );
}

export function Dashboard() {
  return (
    <Card title="Monthly Summary">
      <p>Revenue grew 18% month-over-month.</p>
    </Card>
  );
}
```

---

### Q08. How does `useState` work and why must state updates be immutable?

#### Answer:
`useState(initialValue)` returns a `[value, setValue]` tuple persisted across re-renders by React's internal hook linked list on the component's Fiber node.
- When you call `setValue(nextValue)`, React checks `Object.is(currentValue, nextValue)`.
- If you mutate an object or array in place (`items.push('x'); setItems(items);`), `Object.is` returns `true` (same memory reference), so React **bails out and skips re-rendering**. Creating a new object/array reference triggers reconciliation cleanly.

#### Example:
```tsx
function TagList() {
  const [tags, setTags] = useState<string[]>(['react', 'typescript']);

  const addTag = (newTag: string) => {
    // BAD: tags.push(newTag); setTags(tags); -> same reference, no re-render
    // GOOD: return a brand-new array
    setTags((prev) => [...prev, newTag]);
  };

  return (
    <div>
      <button onClick={() => addTag('hooks')}>Add Tag</button>
      <ul>{tags.map((t) => <li key={t}>{t}</li>)}</ul>
    </div>
  );
}
```

---

### Q09. Why should you use functional state updates (`setCount(prev => prev + 1)`) instead of passing the state variable directly?

#### Answer:
React **batches** multiple state updates within an event handler or async callback and reads state as a snapshot for that render. Calling `setCount(count + 1)` three times in one click handler reads the same stale `count` snapshot (`0 + 1` three times $\rightarrow$ `1`). Passing an updater function `prev => prev + 1` queues transformations that React executes sequentially against the latest pending state (`0 -> 1 -> 2 -> 3`).

#### Example:
```tsx
function TripleCounter() {
  const [count, setCount] = useState(0);

  const incrementThreeTimes = () => {
    // Each updater receives the most recent pending state
    setCount((prev) => prev + 1);
    setCount((prev) => prev + 1);
    setCount((prev) => prev + 1);
  };

  return <button onClick={incrementThreeTimes}>Count: {count}</button>;
}
```

---

### Q10. What is lazy state initialization in `useState` and when should you use it?

#### Answer:
Passing a **function reference** `useState(() => computeInitial())` instead of a direct value `useState(computeInitial())` tells React to execute that initializer **only on the initial mount** rather than re-running an expensive calculation on every subsequent re-render (even though `useState` discards the argument after mount). Use it for reading `localStorage`, parsing large JSON, or building initial data structures.

#### Example:
```tsx
function ThemeSettings() {
  // BAD: JSON.parse(localStorage.getItem(...)) runs on EVERY re-render
  // const [prefs, setPrefs] = useState(JSON.parse(localStorage.getItem('prefs') || '{}'));

  // GOOD: initializer function runs ONCE on initial mount
  const [prefs, setPrefs] = useState<{ dark: boolean }>(() => {
    const raw = localStorage.getItem('prefs');
    return raw ? JSON.parse(raw) : { dark: false };
  });

  return (
    <button onClick={() => setPrefs((p) => ({ dark: !p.dark }))}>
      Theme: {prefs.dark ? 'Dark' : 'Light'}
    </button>
  );
}
```

---

### Q11. Why does `console.log(state)` immediately after `setState` print the old value?

#### Answer:
State behaves like an **immutable snapshot per render**. Calling `setState` does **not** mutate the local `const` variable in the currently executing closure; it schedules a future re-render with the new state value. Every line inside the current event handler still sees the state snapshot from the render that created that handler.

#### Example:
```tsx
function SnapshotDemo() {
  const [step, setStep] = useState(1);

  const handleNext = () => {
    const nextStep = step + 1;
    setStep(nextStep);
    console.log('Current render snapshot:', step); // Prints 1
    console.log('Computed next value:', nextStep); // Prints 2
  };

  return <button onClick={handleNext}>Step {step}</button>;
}
```

---

### Q12. How do you update nested objects and arrays safely in React state?

#### Answer:
Because React compares state by reference, every level of a nested object along the path of change must be copied (using spread syntax `{ ...obj }` or array methods like `map`, `filter`, `[...arr]`) while leaving untouched siblings shared. Keep state as flat as possible; for deeply nested structures, consider `useReducer` or `use-immer`.

#### Example:
```tsx
interface Todo {
  id: number;
  text: string;
  done: boolean;
}

function TodoApp() {
  const [todos, setTodos] = useState<Todo[]>([
    { id: 1, text: 'Read Fiber docs', done: false },
  ]);

  const toggleTodo = (id: number) => {
    setTodos((prev) =>
      prev.map((todo) =>
        todo.id === id ? { ...todo, done: !todo.done } : todo
      )
    );
  };

  const removeTodo = (id: number) => {
    setTodos((prev) => prev.filter((todo) => todo.id !== id));
  };

  return (
    <ul>
      {todos.map((t) => (
        <li key={t.id}>
          <span onClick={() => toggleTodo(t.id)}>
            {t.done ? '✓ ' : ''}{t.text}
          </span>
          <button onClick={() => removeTodo(t.id)}>Delete</button>
        </li>
      ))}
    </ul>
  );
}
```

---

### Q13. How does `useEffect` work and what do the three dependency array forms mean?

#### Answer:
`useEffect(setup, dependencies?)` synchronizes a component with an external system (network requests, DOM APIs, WebSockets, timers) **after** React commits the render to the DOM and the browser paints.
1. **No dependency array (`useEffect(fn)`)**: Runs after **every single render**.
2. **Empty array (`useEffect(fn, [])`)**: Runs **once after mount** (and cleans up on unmount).
3. **With dependencies (`useEffect(fn, [a, b])`)**: Runs after mount and after any render where `Object.is(prev, next)` is `false` for at least one dependency.

#### Example:
```tsx
import { useEffect, useState } from 'react';

function DocumentTitle({ title }: { title: string }) {
  const [clicks, setClicks] = useState(0);

  // Syncs document.title only when `title` changes, ignoring `clicks` updates
  useEffect(() => {
    document.title = title;
  }, [title]);

  return <button onClick={() => setClicks((c) => c + 1)}>Clicks: {clicks}</button>;
}
```

---

### Q14. What is the `useEffect` cleanup function and when does React execute it?

#### Answer:
If the callback passed to `useEffect` returns a function, React treats it as a **cleanup function**. React runs the cleanup:
1. **Before** re-running the effect when dependencies change (with the *previous* render's closure values).
2. **When** the component unmounts from the tree.
This prevents memory leaks, duplicate event listeners, dangling intervals, and stale WebSocket connections.

#### Example:
```tsx
function WindowWidthTracker() {
  const [width, setWidth] = useState(window.innerWidth);

  useEffect(() => {
    const onResize = () => setWidth(window.innerWidth);
    window.addEventListener('resize', onResize);

    // Cleanup runs on unmount (or before next effect run)
    return () => {
      window.removeEventListener('resize', onResize);
    };
  }, []);

  return <p>Viewport width: {width}px</p>;
}
```

---

### Q15. How do you safely fetch data inside `useEffect` and avoid race conditions or memory leaks?

#### Answer:
An effect callback cannot be `async` directly (because `async` functions return a Promise, whereas `useEffect` expects either `undefined` or a synchronous cleanup function). Define an async function inside the effect and use an **`AbortController`** (or a boolean `ignore` flag) in the cleanup function so out-of-order responses from earlier requests cannot overwrite newer state.

#### Example:
```tsx
function UserProfile({ userId }: { userId: string }) {
  const [user, setUser] = useState<{ name: string } | null>(null);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();

    async function loadUser() {
      try {
        setError(null);
        const res = await fetch(`/api/users/${userId}`, {
          signal: controller.signal,
        });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const data = await res.json();
        setUser(data);
      } catch (err) {
        if ((err as Error).name !== 'AbortError') {
          setError((err as Error).message);
        }
      }
    }

    loadUser();
    return () => controller.abort(); // Cancels stale in-flight request
  }, [userId]);

  if (error) return <p role="alert">{error}</p>;
  return <p>{user ? user.name : 'Loading...'}</p>;
}
```

---

### Q16. Why are `key` props required when rendering lists, and why is using array index as `key` often an anti-pattern?

#### Answer:
React uses `key` to match elements in a list between renders so it knows which items were added, removed, or reordered.
- **Why array index breaks**: If items are prepended, inserted in the middle, sorted, or deleted, array indices shift (`0 -> 1`). React matches old index `0` with new index `0` (a completely different item!), causing **corrupted local component state** (wrong checkbox checked, wrong input value) and unnecessary DOM mutations.
- **Rule**: Always use a stable, unique ID from your data (`item.id`), and only fall back to index for strictly static, never-reordered lists.

#### Example:
```tsx
interface Item {
  id: string;
  label: string;
}

function EditableList({ items }: { items: Item[] }) {
  return (
    <ul>
      {/* GOOD: stable domain ID preserves each row's input state across reorders */}
      {items.map((item) => (
        <li key={item.id}>
          <input defaultValue={item.label} />
        </li>
      ))}
    </ul>
  );
}
```

---

### Q17. What are the standard ways to implement conditional rendering in JSX, and what is the `0 && <Component />` pitfall?

#### Answer:
Common patterns include early `return`, ternary expressions (`cond ? <A /> : <B />`), and logical AND (`cond && <A />`).
- **The `0 && <Component />` pitfall**: JavaScript's `&&` returns the left-hand falsy operand directly. React ignores `false`, `null`, and `undefined` in JSX, **but renders the number `0`** on screen! Always coerce counts to a boolean (`items.length > 0 && <List />` or `Boolean(count) && ...`).

#### Example:
```tsx
function NotificationBadge({ count }: { count: number }) {
  return (
    <div>
      {/* BAD: renders literal "0" when count === 0 */}
      {/* {count && <span>{count} unread</span>} */}

      {/* GOOD: left side evaluates strictly to boolean */}
      {count > 0 && <span>{count} unread</span>}
    </div>
  );
}
```

---

### Q18. How does React's SyntheticEvent system work and how does event handling differ from HTML DOM events?

#### Answer:
React wraps native browser events in a cross-browser **`SyntheticEvent`** object and attaches **delegated event listeners at the React root container** (`createRoot` target) rather than on individual DOM nodes.
- **Differences from HTML**:
  1. CamelCase event names (`onClick`, `onChange`, `onSubmit`) instead of lowercase (`onclick`).
  2. Pass a function reference (`onClick={handleClick}`), not a string or immediate invocation.
  3. Call `e.preventDefault()` explicitly instead of returning `false`.

#### Example:
```tsx
import type { FormEvent } from 'react';

export function SearchForm() {
  const handleSubmit = (e: FormEvent<HTMLFormElement>) => {
    e.preventDefault(); // Prevents full-page browser reload
    const formData = new FormData(e.currentTarget);
    console.log('Query:', formData.get('q'));
  };

  return (
    <form onSubmit={handleSubmit}>
      <input name="q" placeholder="Search..." />
      <button type="submit">Go</button>
    </form>
  );
}
```

---

### Q19. What is the difference between Controlled and Uncontrolled form components?

#### Answer:
- **Controlled Component**: Form input value is driven by React state (`value={email}` + `onChange`). React is the single source of truth, enabling instant validation, character masking, and conditional disabling.
- **Uncontrolled Component**: The DOM element maintains its own internal value, accessed on submit via `ref` or `FormData` (`defaultValue`). Reduces re-renders on every keystroke for large or simple forms.

#### Example:
```tsx
// Controlled Input
function ControlledEmail() {
  const [email, setEmail] = useState('');
  const isValid = email.includes('@');

  return (
    <div>
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
      />
      <button disabled={!isValid}>Submit</button>
    </div>
  );
}

// Uncontrolled Input via FormData
function UncontrolledForm() {
  const onSubmit = (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    const data = new FormData(e.currentTarget);
    console.log(data.get('username'));
  };

  return (
    <form onSubmit={onSubmit}>
      <input name="username" defaultValue="alice" />
      <button type="submit">Save</button>
    </form>
  );
}
```

---

### Q20. What does "Lifting State Up" mean and when should you apply it?

#### Answer:
When two or more sibling components need to read or synchronize the same changing data, **lift the state up** to their closest common ancestor. The parent owns the state via `useState` and passes the current value and update callback down as props. This preserves a **single source of truth**.

#### Example:
```tsx
function TemperatureInput({
  scale,
  value,
  onChange,
}: {
  scale: 'C' | 'F';
  value: string;
  onChange: (val: string) => void;
}) {
  return (
    <label>
      {scale}°:
      <input value={value} onChange={(e) => onChange(e.target.value)} />
    </label>
  );
}

export function TemperatureCalculator() {
  const [celsius, setCelsius] = useState('20');
  const fahrenheit = celsius === '' ? '' : String((Number(celsius) * 9) / 5 + 32);

  return (
    <div>
      <TemperatureInput scale="C" value={celsius} onChange={setCelsius} />
      <TemperatureInput
        scale="F"
        value={fahrenheit}
        onChange={(f) => setCelsius(f === '' ? '' : String(((Number(f) - 32) * 5) / 9))}
      />
    </div>
  );
}
```

---

### Q21. What is Prop Drilling and what problems does it cause in growing component trees?

#### Answer:
**Prop Drilling** occurs when data is threaded through multiple intermediate components that do not use the prop themselves, solely to reach a deeply nested child.
- **Problems**: Tightly couples middle layout components to unrelated data shapes, clutters type signatures, and forces refactoring across many files whenever a prop is added or renamed.
- **Solutions**: Component composition (`children` / slot props), React Context API, or state libraries (Zustand, Redux Toolkit).

#### Example:
```tsx
// Prop drilling: Layout and Sidebar don't need `user`, only Avatar does
function App() {
  const user = { name: 'Sam' };
  return <Layout user={user} />;
}
function Layout({ user }: { user: { name: string } }) {
  return <Sidebar user={user} />;
}
function Sidebar({ user }: { user: { name: string } }) {
  return <Avatar user={user} />;
}
function Avatar({ user }: { user: { name: string } }) {
  return <span>{user.name}</span>;
}

// Fix via Composition: App passes <Avatar /> directly as a slot
function CleanApp() {
  const user = { name: 'Sam' };
  return (
    <CleanLayout sidebar={<CleanSidebar avatar={<Avatar user={user} />} />} />
  );
}
```

---

### Q22. How does the Context API (`createContext` and `useContext`) solve prop drilling?

#### Answer:
`createContext(defaultValue)` creates a context channel. Wrapping a subtree in `<MyContext.Provider value={...}>` (or `<MyContext value={...}>` directly in React 19) allows any descendant at any depth to subscribe to that value with `useContext(MyContext)` without passing props through intermediate layers.

#### Example:
```tsx
import { createContext, useContext, useState, type ReactNode } from 'react';

type Theme = 'light' | 'dark';
const ThemeContext = createContext<{ theme: Theme; toggle: () => void } | null>(null);

export function ThemeProvider({ children }: { children: ReactNode }) {
  const [theme, setTheme] = useState<Theme>('light');
  const toggle = () => setTheme((t) => (t === 'light' ? 'dark' : 'light'));

  return (
    <ThemeContext.Provider value={{ theme, toggle }}>
      {children}
    </ThemeContext.Provider>
  );
}

export function ThemeToggleButton() {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error('ThemeToggleButton must be used inside ThemeProvider');
  return <button onClick={ctx.toggle}>Current: {ctx.theme}</button>;
}
```

---

### Q23. What are React Fragments (`<></>` and `<React.Fragment>`) and when must you use the explicit syntax?

#### Answer:
A component must return a single root expression. **Fragments** let you group multiple sibling elements without adding an extra wrapper `<div>` to the real DOM (preserving valid HTML such as `<tr><td>...</td></tr>` or CSS Flex/Grid layouts).
- **Explicit `<Fragment key={...}>` requirement**: The shorthand `<></>` does **not** accept any props, so whenever you return multiple sibling elements per iteration inside `.map()`, you must use `<Fragment key={item.id}>`.

#### Example:
```tsx
import { Fragment } from 'react';

function Glossary({ terms }: { terms: { id: string; term: string; def: string }[] }) {
  return (
    <dl>
      {terms.map((item) => (
        <Fragment key={item.id}>
          <dt>{item.term}</dt>
          <dd>{item.def}</dd>
        </Fragment>
      ))}
    </dl>
  );
}
```

---

### Q24. What is `<React.StrictMode>` and why does it run components and effects twice in development?

#### Answer:
`<StrictMode>` is a **development-only** diagnostic wrapper (completely stripped in production builds). In React 18/19 development mode, it intentionally:
1. Double-invokes component render functions, `useState` updaters, and `useMemo` callbacks to expose impure rendering side effects.
2. Runs `useEffect` setup $\rightarrow$ cleanup $\rightarrow$ setup once extra on mount to verify that effects properly clean up subscriptions, timers, and aborted fetches.

#### Example:
```tsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import App from './App';

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

---

### Q25. What are React Portals (`createPortal`) and why are they ideal for modals and tooltips?

#### Answer:
`createPortal(children, domNode)` renders JSX into a **different DOM container outside the parent component's DOM hierarchy** (such as `document.body`), while keeping the component in the **React virtual tree**.
- **Benefits**: Prevents parent CSS `overflow: hidden` or `z-index` stacking contexts from clipping modals/tooltips, while React Context and event bubbling still flow through the React component tree as expected.

#### Example:
```tsx
import { createPortal } from 'react-dom';
import type { ReactNode } from 'react';

export function Modal({ isOpen, children }: { isOpen: boolean; children: ReactNode }) {
  if (!isOpen) return null;

  return createPortal(
    <div className="modal-backdrop" role="dialog" aria-modal="true">
      <div className="modal-content">{children}</div>
    </div>,
    document.body
  );
}
```

---

### Q26. How do `useRef` and DOM refs work for imperative actions like focusing inputs?

#### Answer:
`useRef(initialValue)` returns a mutable `{ current: initialValue }` object whose identity persists across every render. Passing `ref={inputRef}` to a JSX element tells React to assign the underlying DOM node to `inputRef.current` after commit (and reset it to `null` on unmount, or run a ref cleanup function in React 19).

#### Example:
```tsx
import { useRef } from 'react';

export function FocusSearchInput() {
  const inputRef = useRef<HTMLInputElement>(null);

  return (
    <div>
      <input ref={inputRef} type="text" placeholder="Press button to focus" />
      <button onClick={() => inputRef.current?.focus()}>Focus Input</button>
    </div>
  );
}
```

---

### Q27. What is the difference between `useRef` and `useState`?

#### Answer:
| Feature | `useState` | `useRef` |
| :--- | :--- | :--- |
| **Triggers re-render on change?** | **Yes** | **No** (mutating `.current` is silent) |
| **Update timing** | Asynchronous / batched for next render | Synchronous, immediately readable |
| **Typical use cases** | UI data shown in JSX | DOM references, timer IDs, previous values, third-party instances |

#### Example:
```tsx
function Stopwatch() {
  const [seconds, setSeconds] = useState(0);
  // Storing interval ID in a ref avoids re-rendering when starting/stopping
  const timerRef = useRef<number | null>(null);

  const start = () => {
    if (timerRef.current !== null) return;
    timerRef.current = window.setInterval(() => setSeconds((s) => s + 1), 1000);
  };

  const stop = () => {
    if (timerRef.current !== null) {
      clearInterval(timerRef.current);
      timerRef.current = null;
    }
  };

  return (
    <div>
      <p>{seconds}s</p>
      <button onClick={start}>Start</button>
      <button onClick={stop}>Stop</button>
    </div>
  );
}
```

---

### Q28. What is Unidirectional Data Flow in React and why does it make debugging easier?

#### Answer:
In React, data flows strictly **one way — top-down** from parent components to child components via props, while child components notify parents of user actions by calling callback functions passed down as props. Unlike two-way data binding where any view can silently mutate shared models, unidirectional flow guarantees that state mutations have a single predictable origin.

#### Example:
```tsx
function ChildFilter({ query, onQueryChange }: { query: string; onQueryChange: (q: string) => void }) {
  // Data flows down (`query`); intent flows up (`onQueryChange`)
  return <input value={query} onChange={(e) => onQueryChange(e.target.value)} />;
}
```

---

### Q29. What makes a React component "pure" and what are side effects during render?

#### Answer:
A React component is **pure** if:
1. Given the same props, state, and context, it always returns the exact same JSX.
2. It does not mutate pre-existing variables, objects, DOM nodes, or trigger network/storage calls during the render body.
Side effects belong inside **event handlers** (triggered by user actions) or **`useEffect`** (synchronization after commit), never directly in the render body.

#### Example:
```tsx
// BAD: Mutates external variable during render (breaks Concurrent Mode & StrictMode)
let renderCount = 0;
function ImpureBadge() {
  renderCount += 1;
  return <span>{renderCount}</span>;
}

// GOOD: Pure render output based purely on props/state
function PureBadge({ label }: { label: string }) {
  return <span>{label}</span>;
}
```

---

### Q30. How do default exports and named exports affect React components, and how do you type component props in TypeScript?

#### Answer:
- **Named exports (`export function Button() {}`)** enforce consistent naming across imports, improve IDE auto-imports, and support cleaner tree-shaking/barrel refactoring. **Default exports (`export default function Page() {}`)** are required by framework file conventions (like Next.js `page.tsx`) and `React.lazy()`.
- In TypeScript, type props with `interface` or `type` and use `React.ComponentPropsWithoutRef<'button'>` when wrapping native HTML elements.

#### Example:
```tsx
import type { ComponentPropsWithoutRef } from 'react';

interface PrimaryButtonProps extends ComponentPropsWithoutRef<'button'> {
  variant?: 'solid' | 'outline';
}

export function PrimaryButton({ variant = 'solid', children, ...rest }: PrimaryButtonProps) {
  return (
    <button data-variant={variant} {...rest}>
      {children}
    </button>
  );
}
```

---

### Q31. How do you style React components (CSS Modules, Tailwind CSS, inline styles) and dynamically toggle classes?

#### Answer:
- **CSS Modules (`Button.module.css`)**: Locally scopes class names at build time (`styles.btnPrimary`), avoiding global CSS collisions.
- **Utility CSS (Tailwind CSS)**: Composes atomic utility classes directly in `className`.
- **Inline `style` prop**: Accepts a camelCased JS object (`{ backgroundColor: 'navy' }`), best reserved for truly dynamic runtime measurements (like `transform` coordinates) because it cannot use `:hover` or media queries.

#### Example:
```tsx
interface AlertProps {
  severity: 'info' | 'error';
  message: string;
}

export function Alert({ severity, message }: AlertProps) {
  const toneClass = severity === 'error' ? 'bg-red-100 text-red-800' : 'bg-blue-100 text-blue-800';

  return (
    <div role="alert" className={`rounded px-4 py-2 ${toneClass}`}>
      {message}
    </div>
  );
}
```

---

### Q32. What is the difference between `createRoot` (React 18+) and legacy `ReactDOM.render`?

#### Answer:
`ReactDOM.createRoot(container).render(<App />)` replaced `ReactDOM.render(<App />, container)` in React 18:
1. Enables **Concurrent Rendering** features (`useTransition`, `useDeferredValue`, Suspense streaming).
2. Enables **Automatic Batching** across promises, `setTimeout`, and native event listeners (not just React event handlers).
3. Removes deprecated legacy lifecycle assumptions and adds `hydrateRoot` for SSR hydration.

#### Example:
```tsx
import { createRoot } from 'react-dom/client';
import { App } from './App';

const container = document.getElementById('root');
if (!container) throw new Error('Root container #root not found');

const root = createRoot(container);
root.render(<App />);
```

---

### Q33. How do client-side routers (like React Router) manage navigation without full-page reloads?

#### Answer:
Client-side routers intercept `<Link>` clicks, prevent the browser's default HTTP navigation, update the browser URL bar via the **HTML5 History API (`window.history.pushState`)**, listen for `popstate` events (Back/Forward buttons), and match the URL against a route table to swap React components in memory.

#### Example:
```tsx
import { BrowserRouter, Routes, Route, Link } from 'react-router-dom';

export function AppRouter() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Home</Link>
        <Link to="/users/42">User 42</Link>
      </nav>
      <Routes>
        <Route path="/" element={<h1>Home</h1>} />
        <Route path="/users/:id" element={<h1>User Profile</h1>} />
      </Routes>
    </BrowserRouter>
  );
}
```

---

### Q34. What are common beginner React mistakes that cause infinite re-render loops?

#### Answer:
1. **Calling `setState` unconditionally during render**: Re-renders immediately trigger `setState` again.
2. **Passing an invoked function to an event handler**: `onClick={setCount(count + 1)}` instead of `onClick={() => setCount(count + 1)}`.
3. **Updating a state variable inside a `useEffect` that lists that same state in its dependencies** without a guard, or putting a freshly created object/array literal in the dependency array when `useEffect` sets state.

#### Example:
```tsx
// BAD: Infinite loop because `options` is a new object reference every render
function BrokenFetch({ query }: { query: string }) {
  const [data, setData] = useState(null);
  const options = { query }; // New object identity on every render!

  useEffect(() => {
    fetch('/api?q=' + options.query).then((r) => r.json()).then(setData);
  }, [options]); // Triggers effect -> setData -> re-render -> new options -> infinite loop!

  return <pre>{JSON.stringify(data)}</pre>;
}

// GOOD: Depend only on primitive `query`
function SafeFetch({ query }: { query: string }) {
  const [data, setData] = useState(null);
  useEffect(() => {
    fetch('/api?q=' + query).then((r) => r.json()).then(setData);
  }, [query]);
  return <pre>{JSON.stringify(data)}</pre>;
}
```
