# Frontend Interview Q&A

Concise, easy-to-understand answers tailored for quick reading and confident 30–60 second interview delivery.

---

## 2. JavaScript Fundamentals

### 1. `var` vs `let` vs `const`? (Scope, hoisting, temporal dead zone)
- **`var`**: Function-scoped, hoisted and initialized as `undefined` (can be accessed before declaration without throwing), and can be redeclared/reassigned.
- **`let`**: Block-scoped (`{}`), hoisted but **not** initialized—accessing it before declaration throws a `ReferenceError` because it's in the **Temporal Dead Zone (TDZ)**. Can be reassigned, not redeclared in the same scope.
- **`const`**: Same scope and TDZ rules as `let`, except it cannot be reassigned (note: object/array *properties* can still be mutated, just not the binding).
- **Interview tip**: Default to `const`, use `let` when reassignment is needed, and avoid `var` to prevent scope leaks.

### 2. What is hoisting?
Hoisting is JavaScript's behavior of moving variable and function declarations to the top of their scope during the compilation/creation phase before code runs.
- **Function declarations** (`function foo() {}`) are fully hoisted (can be called before they appear in code).
- **`var`** is hoisted and initialized to `undefined`.
- **`let` / `const` / `class`** are hoisted, but stay uninitialized in the **TDZ** until execution reaches their line.
- **Function expressions / arrow functions** assigned to `const`/`let` follow variable hoisting rules, not function hoisting.

### 3. What is a closure? Give a real use case.
A **closure** is a function that remembers and accesses variables from its outer (lexical) scope even after the outer function has finished executing.
- **Use cases**:
  1. **Data privacy / encapsulation**: Keeping a `count` variable private inside a `createCounter()` function and only exposing `increment()`.
  2. **Debounce / Throttle**: Remembering the `timerId` across multiple event calls.
  3. **Function factories**: `multiplyBy(2)` returning `(n) => n * 2`.

```js
function createCounter() {
  let count = 0; // private via closure
  return () => ++count;
}
```

### 4. Explain the event loop: call stack, microtasks, macrotasks.
JavaScript is single-threaded. The **Event Loop** coordinates async execution:
1. **Call Stack**: Runs synchronous code line by line.
2. **Web APIs**: Handle async operations (`fetch`, `setTimeout`, DOM events) outside the stack.
3. **Queues**: When async tasks finish, callbacks go to:
   - **Microtask Queue** (higher priority): `Promise.then/catch/finally`, `queueMicrotask`, `MutationObserver`.
   - **Macrotask (Task) Queue** (lower priority): `setTimeout`, `setInterval`, `setImmediate`, UI rendering.
4. **Order**: Run all synchronous code → drain **all** microtasks → run **one** macrotask → drain all microtasks again → repeat. That's why `Promise.resolve().then(...)` always runs before `setTimeout(..., 0)`.

### 5. `==` vs `===`?
- **`==` (Loose equality)**: Compares values *after* type coercion (e.g., `'5' == 5` is `true`, `null == undefined` is `true`).
- **`===` (Strict equality)**: Compares both value **and** type without coercion (`'5' === 5` is `false`).
- Always use `===` (except occasionally `x == null` to check both `null` and `undefined`).

### 6. How does `this` work? Arrow vs regular functions?
- **Regular functions**: `this` is **dynamic**—determined by *how* the function is called:
  - Method call (`obj.fn()`): `this` = `obj`.
  - Standalone call (`fn()`): `undefined` in strict mode, `window`/`global` in sloppy mode.
  - `new fn()`: `this` = newly created object.
  - `call`/`apply`/`bind`: `this` = explicitly passed object.
- **Arrow functions**: `this` is **lexical**—they don't have their own `this`; they inherit `this` from the enclosing scope where they were defined. `call`/`apply`/`bind` cannot change an arrow function's `this`.

### 7. `call`, `apply`, `bind`?
All three explicitly set the `this` context of a function:
- **`call(thisArg, arg1, arg2)`**: Invokes the function immediately with comma-separated args.
- **`apply(thisArg, [arg1, arg2])`**: Invokes immediately with an array of args.
- **`bind(thisArg, arg1)`**: Returns a **new function** with `this` (and optional preset args) permanently bound, to be called later.

### 8. Promises vs `async/await`. How do you handle errors in each?
Both handle asynchronous operations without callback hell; `async/await` is syntactic sugar over Promises that makes async code look synchronous and easier to read.
- **Promises**: Handle errors with `.catch(err => ...)` at the end of a `.then()` chain.
- **`async/await`**: Wrap `await` calls in `try { ... } catch (err) { ... }` (or attach `.catch()` to the returned Promise).

### 9. `Promise.all` vs `allSettled` vs `race` vs `any`?
All take an iterable of promises and return a single promise:
- **`Promise.all`**: Resolves when **all** fulfill (returns array of results). Rejects immediately if **any** rejects (fail-fast).
- **`Promise.allSettled`**: Waits for **all** to finish regardless of outcome; returns array of `{ status: 'fulfilled', value }` or `{ status: 'rejected', reason }`. Never rejects.
- **`Promise.race`**: Settles (fulfills or rejects) as soon as the **first** promise settles.
- **`Promise.any`**: Resolves with the **first fulfilled** promise. Rejects (with `AggregateError`) only if **all** reject.

### 10. Shallow vs deep copy?
- **Shallow copy**: Copies only the top-level properties; nested objects/arrays still share the same memory references (`{ ...obj }`, `Object.assign()`, `arr.slice()`). Mutating a nested object affects the original.
- **Deep copy**: Recursively clones all nested levels so the copy is completely independent.
  - Modern built-in: `structuredClone(obj)` (handles circular refs, `Date`, `Map`, `Set`; doesn't clone functions).
  - Older hack: `JSON.parse(JSON.stringify(obj))` (loses functions, `undefined`, `Date`, `Map`/`Set`).

### 11. `map`, `filter`, `reduce`, `forEach`: differences?
- **`map`**: Transforms every item and returns a **new array** of the same length.
- **`filter`**: Keeps items passing a condition and returns a **new array** (same or shorter length).
- **`reduce`**: Accumulates array items into a **single value** (number, object, array, etc.).
- **`forEach`**: Loops for side effects (logging, mutating external state) and returns `undefined`. Cannot be chained or broken out of with `break`.

### 12. Debounce vs throttle. Implement debounce.
- **Debounce**: Delays execution until `wait` ms have passed *without* the event firing again. (Use case: search input autocomplete, window resize end.)
- **Throttle**: Guarantees execution at most once every `wait` ms while the event keeps firing. (Use case: scroll position tracking, button spam prevention.)

```js
function debounce(fn, delay) {
  let timerId;
  return function (...args) {
    clearTimeout(timerId);
    timerId = setTimeout(() => fn.apply(this, args), delay);
  };
}
```

### 13. What is event delegation / bubbling / capturing?
- **Capturing**: Event travels down from `window` → `document` → target element.
- **Bubbling** (default): Event travels up from target element → parent → `document`.
- **Event Delegation**: Attaching a single event listener to a parent element instead of many child elements, using `event.target` (or `event.target.closest(...)`) during bubbling to handle child clicks. Saves memory and works automatically for dynamically added children.

### 14. `null` vs `undefined`?
- **`undefined`**: A variable is declared but not assigned a value, a missing function argument, or a missing object property. (Default "nothing" from JS.)
- **`null`**: Intentional assignment representing "no value" or "empty". (Explicit "nothing" from the developer.)
- Note: `typeof undefined === 'undefined'`, while `typeof null === 'object'` (a famous legacy JS bug).

### 15. What are prototypes and prototypal inheritance?
Every JS object has an internal `[[Prototype]]` link to another object. When you access a property or method that doesn't exist on the object itself, JS walks up the **prototype chain** until it finds it or reaches `null`.
- **Prototypal inheritance**: Objects inherit properties/methods directly from other objects via this chain (under the hood, ES6 `class` and `extends` are syntactic sugar over prototypes).

---

## 3. React Core

### 16. What is the Virtual DOM and how does reconciliation work?
- **Virtual DOM**: A lightweight in-memory JS object representation of the real DOM.
- **Reconciliation**: When state/props change, React creates a new Virtual DOM tree, **diffs** it against the previous tree (using heuristics like comparing element types and `key`s in $O(n)$ time), and batches only the minimal necessary updates to the real DOM.

### 17. Why do lists need `key`? Why is index as `key` risky?
- **`key`** gives React a stable identity for each element across renders so it knows which items were added, removed, or reordered.
- **Why index is risky**: If items are reordered, inserted, or deleted, array indices shift. React will match the wrong component state/DOM nodes (e.g., an input's typed text or checkbox state stays at index 0 even though the item moved to index 1). Index is only safe for static lists that never reorder or change.

### 18. Props vs state?
- **Props**: Read-only inputs passed *into* a component from its parent. A component cannot mutate its own props.
- **State**: Internal, mutable data managed *by* the component itself. Updating state triggers a re-render.

### 19. Controlled vs uncontrolled components?
- **Controlled**: React state is the single source of truth (`value={val}` + `onChange={e => setVal(e.target.value)}`). Best for instant validation, conditional disabling, and formatting.
- **Uncontrolled**: The DOM itself holds the value, accessed via a `ref` (`inputRef.current.value`) on submit. Simpler for quick forms or integrating non-React libraries.

### 20. Explain `useEffect` and its dependency array. What does the cleanup function do?
`useEffect` runs side effects (API calls, subscriptions, DOM manipulation) **after** the component renders and paints.
- **Dependency array**:
  - **Omitted**: Runs after *every* render.
  - **`[]` (empty)**: Runs *once* on mount (and cleanup on unmount).
  - **`[a, b]`**: Runs on mount and whenever `a` or `b` changes (compared via `Object.is`).
- **Cleanup function** (returned from `useEffect`): Runs before the effect re-runs and when the component unmounts. Used to cancel timers, abort fetches, or unsubscribe from listeners to prevent memory leaks.

### 21. `useState` vs `useRef`?
- **`useState`**: Triggers a re-render when updated; value updates are asynchronous/batched for the next render.
- **`useRef`**: Returns a mutable `{ current }` object that persists across renders **without** triggering a re-render when `.current` changes. Used for DOM references (`ref={inputRef}`) or storing mutable values like timer IDs or previous state.

### 22. `useMemo` vs `useCallback` vs `React.memo`, and when not to use them?
- **`React.memo(Comp)`**: Skips re-rendering `Comp` if its props haven't shallowly changed.
- **`useMemo(() => value, deps)`**: Caches a *computed value* between renders.
- **`useCallback(fn, deps)`**: Caches a *function reference* between renders (so child components wrapped in `React.memo` don't see a "new" function prop).
- **When NOT to use them**: Don't sprinkle them everywhere prematurely—memoization has memory and comparison overhead. Skip it for cheap calculations, components that always receive new props anyway, or when `children` is JSX (which creates a new object each render). Profile first.

### 23. What causes a component to re-render?
1. Its own **state** changes (`useState`, `useReducer`).
2. Its **parent** re-renders (even if props didn't change, unless wrapped in `React.memo`).
3. A **Context** value it consumes changes.
4. A custom hook it uses updates its state.

### 24. What is prop drilling and how do you avoid it?
**Prop drilling** is passing props down through multiple intermediate components that don't need them, just to reach a deeply nested child.
- **How to avoid it**:
  1. **Component composition** (pass `<Child />` via `children` or slot props—often the cleanest fix).
  2. **Context API** (for low-frequency global data like theme/auth).
  3. **State management libraries** (Zustand, Redux Toolkit) for complex shared state.

### 25. Context API: when is it a bad fit?
When the context value **changes frequently** (like mouse coordinates, typing in an input, or high-frequency store updates). Every component calling `useContext(MyContext)` re-renders whenever *any* part of the context value changes, even if that component only reads one unchanged field. Fix by splitting contexts, memoizing values, or using Zustand/Redux.

### 26. What are custom hooks? Give one you've written.
A **custom hook** is a reusable JavaScript function starting with `use` that encapsulates stateful logic using built-in React hooks (`useState`, `useEffect`, etc.). It shares *logic*, not state (each caller gets its own state).
- **Example**: `useDebounce(value, delay)` (delays updating a search query until the user stops typing) or `useLocalStorage(key, initialValue)` or `useFetch(url)`.

### 27. Rules of hooks, and why do they exist?
1. **Only call hooks at the top level** (never inside loops, conditions, or nested functions).
2. **Only call hooks from React function components or custom hooks**.
- **Why**: React tracks hook states internally as a linked list/array by **call order** on every render. If a hook is skipped conditionally, the indices shift and state gets mapped to the wrong hook.

### 28. What are Error Boundaries?
Error Boundaries are React components (traditionally class components implementing `getDerivedStateFromError` and `componentDidCatch`, or libraries like `react-error-boundary`) that catch JavaScript errors anywhere in their child component tree during rendering/lifecycle and display a fallback UI instead of crashing the whole app.
- **Limitation**: They do **not** catch errors in event handlers, async code (`setTimeout`/`fetch`), or SSR.

### 29. What is lifting state up?
Moving shared state from two or more sibling components up to their **closest common ancestor**, then passing the state and setter down via props so the siblings stay in sync.

### 30. React 18/19 features: batching, `useTransition`, `Suspense`, Server Components?
- **Automatic Batching** (React 18): Multiple `setState` calls inside promises, `setTimeout`, or native events are batched into a single re-render (previously only React event handlers batched).
- **`useTransition`**: Marks a state update as non-urgent (low priority), keeping the UI responsive (e.g., typing stays smooth while filtering a huge list) and providing `isPending`.
- **`Suspense`**: Lets components declaratively wait for async boundaries (lazy-loaded code or data) and show a `fallback` loader.
- **React Server Components (RSC)** (React 18/19): Components that run *only* on the server—zero JS sent to the client bundle, direct access to DB/backend, and seamlessly stream UI to the client. (React 19 also adds `useActionState`, `useOptimistic`, `use()`, and automatic compiler optimizations.)

### 31. Why shouldn't you mutate state directly?
React detects state changes using **shallow reference comparison** (`Object.is(prevState, nextState)`). If you mutate an object or array in place (e.g., `arr.push(x); setArr(arr)`), the reference stays identical, so React thinks nothing changed and **skips re-rendering**. It also breaks `React.memo`, `useEffect` dependency checks, and time-travel debugging. Always return a new reference (`[...arr, x]`, `{ ...obj, a: 1 }`).

---

## 4. Reusable Components & Architecture

### 32. How do you design a reusable component library?
1. **Consistent, predictable Props API**: Standard naming (`variant`, `size`, `disabled`, `className`), sensible defaults, and spreading native HTML props (`...rest`) with `forwardRef`.
2. **Composition over rigid config**: Use `children` and compound components (`<Card><Card.Header /></Card>`) rather than 20 boolean props.
3. **Styling & Variants**: Use design tokens (CSS variables/Tailwind) and tools like `cva` (class-variance-authority) for clean variant handling.
4. **Accessibility (a11y) built-in**: Keyboard navigation, ARIA attributes, focus management (or build on primitives like Radix UI / React Aria).
5. **Documentation & Testing**: Interactive docs via **Storybook** and unit/a11y tests via Jest + RTL.

### 33. Composition vs configuration (many props vs `children`/slots)?
- **Configuration**: Passing lots of props (`title`, `subtitle`, `leftIcon`, `showFooter`, `footerText`). Easy at first, but explodes into prop bloat and rigid edge cases.
- **Composition**: Using `children`, slot props (`header={<Header />}`), or compound components. Keeps components flexible, decoupled, and avoids prop drilling. Prefer composition for layout/container components; use configuration for simple atomic variants (`size="sm"`).

### 34. How do you structure folders in a medium-to-large React app?
Use a **feature-based** structure rather than grouping everything by file type:
```text
src/
  features/          # Domain modules (auth, checkout, dashboard)
    auth/
      components/    # Feature-specific UI
      hooks/         # Feature-specific hooks
      api/           # API calls / React Query hooks
      types.ts
  components/        # Truly shared, generic UI (Button, Modal, Input)
  hooks/             # Shared hooks (useDebounce)
  lib/               # Configured third-party clients (axios, queryClient)
  utils/             # Pure helper functions
```
This keeps related code colocated and makes features easy to scale or delete.

### 35. State management: when would you use Redux Toolkit, Zustand, or React Query?
- **React Query (TanStack Query)**: For **server state** (API fetching, caching, background refetching, pagination, mutations).
- **Zustand**: For lightweight **client/global state** (UI state, modals, theme, cart) with minimal boilerplate.
- **Redux Toolkit**: For **large/complex client state** with strict predictability, middleware needs, or large teams needing standardized patterns and Redux DevTools time-travel.

### 36. Server state vs client state?
- **Server state**: Data owned by the backend, fetched asynchronously, can become stale, and is shared across users (e.g., user profile, product list). Best managed by **React Query / SWR** (handles caching, deduplication, retries, stale-while-revalidate).
- **Client state**: Synchronous, local to the browser session (e.g., modal open/closed, active tab, form input). Best managed by `useState`, `useReducer`, Context, or Zustand.

### 37. How do you translate a Figma design into pixel-accurate, responsive code?
1. **Inspect design tokens**: Extract colors, typography scale, spacing (4px/8px grid), border radii, and shadows into CSS variables or Tailwind config.
2. **Analyze layout & auto-layout**: Map Figma Auto Layout directly to Flexbox/Grid (`gap`, `padding`, `align-items`), avoiding fixed pixel widths/heights where content should flow.
3. **Check responsive breakpoints**: Design mobile-first, verify min/max widths, text truncation (`line-clamp`), and image aspect ratios (`aspect-ratio`, `object-fit`).
4. **Verify states**: Don't forget hover, focus-visible, active, disabled, loading, empty, and error states.

---

## 5. Performance

### 38. How do you find and fix a slow React component?
1. **Measure first**: Use **React DevTools Profiler** (enable "Highlight updates when components render" and record a flamegraph to see what rendered, why, and how long it took). Also check Chrome DevTools Performance tab for long tasks.
2. **Fix**:
   - **Move state down** to the smallest component that needs it so parents don't re-render.
   - **Composition**: Pass heavy children as `children` prop so they don't re-render when wrapper state changes.
   - **Memoization**: Use `React.memo`, `useMemo`, `useCallback` where profiling shows wasted renders or expensive computations.
   - **Virtualize** large lists and **debounce** rapid inputs.

### 39. Code splitting and lazy loading: `React.lazy` + `Suspense`?
Instead of shipping the entire app in one huge JS bundle, **code splitting** breaks routes or heavy components (like a chart or rich text editor) into separate chunks loaded on demand:
```jsx
const HeavyChart = React.lazy(() => import('./HeavyChart'));

<Suspense fallback={<Spinner />}>
  <HeavyChart />
</Suspense>
```
This shrinks initial bundle size and speeds up First Contentful Paint / LCP.

### 40. How do you render a list of 10,000 items?
Use **list virtualization (windowing)** with libraries like **TanStack Virtual** or **react-window**. Instead of mounting 10,000 DOM nodes (which freezes the browser), virtualization only renders the ~10–20 items currently visible in the viewport (plus a small overscan buffer) and recycles/swaps them as the user scrolls.

### 41. What are Core Web Vitals (LCP, INP, CLS)?
Google's key metrics for real-world user experience:
- **LCP (Largest Contentful Paint)** — *Loading*: Time until the largest visible content (hero image/heading) renders. Target: **≤ 2.5s**.
- **INP (Interaction to Next Paint)** — *Interactivity*: Responsiveness from user interaction (click/tap/key) to the next visual frame (replaced FID). Target: **≤ 200ms**.
- **CLS (Cumulative Layout Shift)** — *Visual Stability*: How much visible elements unexpectedly jump around while loading. Target: **≤ 0.1**.

### 42. How do you optimize images and bundle size?
- **Images**: Use modern formats (**WebP / AVIF**), responsive `srcset` / `sizes`, explicit `width`/`height` (prevents CLS), `loading="lazy"` for below-the-fold images, `fetchpriority="high"` for LCP hero images, or `next/image`.
- **Bundle size**: Analyze with `webpack-bundle-analyzer` / `rollup-plugin-visualizer`, use route/component code splitting (`React.lazy`), enable tree-shaking (ES modules), replace heavy libraries (e.g., `moment` → `date-fns`), and serve gzip/Brotli compressed assets.

### 43. How do you ensure cross-browser and cross-device compatibility?
- Use standard CSS/JS with **Autoprefixer** / Browserslist and **Babel/SWC** transpilation.
- Use CSS Reset/Normalize and `box-sizing: border-box`.
- Test responsive layouts across mobile/tablet/desktop viewports, touch vs mouse interactions, and real browsers (Chrome, Safari/WebKit—especially for iOS quirks like `100dvh` vs `100vh`).
- Use feature detection (`@supports` in CSS) rather than browser sniffing.

---

## 6. HTML, CSS & Browser

### 44. Flexbox vs Grid: when to use which?
- **Flexbox (1D)**: Aligning and distributing items along a **single axis** (a row *or* a column)—great for navbars, button groups, centering, and dynamic content-driven sizing.
- **CSS Grid (2D)**: Managing **rows and columns simultaneously**—great for full-page layouts, dashboards, and card grids where alignment across both axes matters.
- They work best together (Grid for the page skeleton, Flexbox inside each card/header).

### 45. CSS specificity, and the box model (`box-sizing`)?
- **Specificity**: Determines which CSS rule wins when multiple rules target the same element. Order from highest to lowest:
  `Inline styles` (1000) > `ID` `#id` (100) > `Class / Attribute / Pseudo-class` `.cls` (10) > `Element / Pseudo-element` `div` (1). (`!important` overrides all, but avoid it.)
- **Box Model**: Every element is a box: `content` → `padding` → `border` → `margin`.
  - `box-sizing: content-box` (default): `width` applies only to content; padding & border add extra size.
  - `box-sizing: border-box` (recommended): `width` includes content + padding + border, making layouts predictable.

### 46. How do you make a layout responsive?
1. **Mobile-first** CSS using `min-width` media queries.
2. **Fluid layouts**: Flexbox (`flex-wrap`), Grid (`auto-fit` / `minmax()`), and percentage/viewport widths instead of fixed `px`.
3. **Relative units**: `rem` for typography/spacing, `%`/`vw`/`dvh` for containers, and `clamp()` for fluid typography.
4. **Viewport meta tag**: `<meta name="viewport" content="width=device-width, initial-scale=1.0">` and responsive images (`max-width: 100%`).

### 47. What is semantic HTML and why does accessibility matter?
- **Semantic HTML**: Using meaningful tags (`<header>`, `<nav>`, `<main>`, `<article>`, `<button>`) instead of generic `<div>`s.
- **Why accessibility (a11y) matters**:
  1. Screen readers and assistive tech rely on semantic structure and keyboard navigation (`Tab`, `Enter`, `Escape`).
  2. It's a legal/compliance requirement in many regions (WCAG) and widens your user base.
  3. Bonus: improves **SEO** and code maintainability.

### 48. `localStorage` vs `sessionStorage` vs `cookies`?
| Feature | `localStorage` | `sessionStorage` | `Cookies` |
| :--- | :--- | :--- | :--- |
| **Capacity** | ~5–10 MB | ~5–10 MB | ~4 KB |
| **Lifespan** | Persists until cleared | Cleared when tab/window closes | Configurable (`Expires`/`Max-Age`) |
| **Sent to server?** | No (client-only) | No (client-only) | Yes, on every HTTP request |
| **Use case** | Theme, user preferences | Multi-step form draft in a tab | Auth tokens (`HttpOnly` + `Secure`) |

### 49. What is CORS?
**CORS (Cross-Origin Resource Sharing)** is a browser security mechanism that blocks a web page from making requests to a different origin (different protocol, domain, or port) unless the **server** explicitly allows it via response headers like `Access-Control-Allow-Origin`.
- Note: Complex requests (like `PUT`, `DELETE`, or custom headers) trigger a **preflight `OPTIONS` request** first. CORS is enforced by the *browser*, not by `curl` or server-to-server calls.

---

## 7. Tooling & Practical

### 50. What does Next.js add over plain React?
Plain React is a client-side UI library (SPA); Next.js is a full-stack React framework that adds:
- **Rendering modes**: SSR (Server-Side Rendering), SSG (Static Site Generation), ISR, and React Server Components—great for SEO and fast initial load.
- **File-based routing** (App Router with layouts, loading, and error states).
- **Full-stack capabilities**: Route Handlers / Server Actions for backend logic without a separate server.
- **Built-in optimizations**: Automatic code splitting, `next/image`, `next/font`, and metadata/SEO APIs.

### 51. How do you call APIs and handle loading/error states?
- In production apps, use **TanStack Query (React Query)** or **SWR**: it gives you `data`, `isLoading`, `isError`, `error`, plus caching, retries, and deduplication out of the box.
- With plain `fetch` + `useEffect`: track `loading` and `error` states, use `try/catch`, check `if (!res.ok) throw new Error(...)` (since `fetch` only rejects on network failure, not HTTP 4xx/5xx), and pass an **`AbortController`** in the cleanup function to cancel stale requests.

### 52. How do you test React components?
Use **Jest** (or **Vitest**) as the test runner + **React Testing Library (RTL)**:
- Test **behavior from the user's perspective** (querying by role, label, or text via `screen.getByRole`, simulating clicks/typing with `userEvent`), **not** internal implementation details or component state.
- Mock network calls at the boundary (e.g., with **MSW — Mock Service Worker**).

### 53. Git: `merge` vs `rebase`, and how do you resolve conflicts?
- **`git merge`**: Combines two branches by creating a new **merge commit**, preserving exact branch history. Safe for shared branches.
- **`git rebase`**: Replays your feature branch commits on top of the target branch, creating a **clean, linear history** (rewrites commit hashes—never rebase a shared/public branch).
- **Resolving conflicts**:
  1. Run `git status` to see conflicted files.
  2. Open each file, inspect `<<<<<<<`, `=======`, `>>>>>>>` markers, keep the intended code, and remove the markers.
  3. Run tests to verify, then `git add <file>` and `git commit` (for merge) or `git rebase --continue` (for rebase).

### 54. TypeScript with React: typing props, `interface` vs `type`?
- **Typing props**:
  ```tsx
  type ButtonProps = {
    variant?: 'primary' | 'secondary';
    children: React.ReactNode;
    onClick: () => void;
  };
  const Button = ({ variant = 'primary', children, onClick }: ButtonProps) => ...;
  ```
- **Generics**: Useful for reusable components like tables or selects (`function Select<T>({ items, onSelect }: SelectProps<T>)`).
- **`interface` vs `type`**: Both can describe object shapes and be extended.
  - **`interface`**: Supports declaration merging and `extends`; great for public library APIs/object contracts.
  - **`type`**: More flexible—can represent **unions** (`'sm' | 'lg'`), intersections, primitives, and tuples. Most React teams pick one (often `type` for props/unions) and stay consistent.
