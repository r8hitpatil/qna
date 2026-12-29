# Interview Revision

One file with all your interview questions: **738 entries** from 5 files, reduced to **356 unique questions**.

**How to use it**
- Read the question, answer aloud, then check. Each answer takes under a minute to say.
- Code is there to support the answer. Read it, but do not recite it.
- Start with section 2. Use the last section the day before the interview.

**What the marks mean**
- `Frontend`, `Web Fundamentals`, `Full-Stack`: the type of list the question came from.
- **[CORRECTED]**: the answer in your notes was wrong, outdated or incomplete, with the reason. There are 15.
- **[ADDED]**: your files had no answer, so I wrote one. There are 22, all about your project.
- **Sources**: the IDs in `raw-questions.md`.

**Please read this about the project answers.** Your files do not describe how the project was built. The [ADDED] answers explain a sound design, not a record of what you did. Use the "Check against your project" line in each one, and say only what is true. "We have not done that yet, but this is how I would do it" is a good interview answer.

All follow-up questions and follow-up answers were written by me. They are not from your files.

## 1. Table of contents

- [2. Revise first](#revise-first)
- [3. JavaScript](#sec-js): 15 questions (JS-1 to JS-15)
- [4. TypeScript](#sec-ts): 1 question (TS-1)
- [5. React](#sec-re): 26 questions (RE-1 to RE-26)
- [6. Next.js](#sec-nx): 3 questions (NX-1 to NX-3)
- [7. HTML](#sec-ht): 86 questions (HT-1 to HT-86)
- [8. CSS](#sec-cs): 113 questions (CS-1 to CS-113)
- [9. Browser and Web Basics](#sec-wb): 16 questions (WB-1 to WB-16)
- [10. Accessibility, SEO and Performance](#sec-ap): 20 questions (AP-1 to AP-20)
- [11. Backend and HTTP](#sec-be): 25 questions (BE-1 to BE-25)
- [12. Databases and SQL](#sec-db): 30 questions (DB-1 to DB-30)
- [13. DevOps and Tooling](#sec-do): 1 question (DO-1)
- [14. Project Deep Dive (Delivery App)](#sec-pd): 13 questions (PD-1 to PD-13)
- [15. System Design and Scaling](#sec-sd): 6 questions (SD-1 to SD-6)
- [16. HR and Behavioural](#sec-hr): 1 question (HR-1)
- [17. Topics your files do not cover](#gaps)
- [18. Last-day cheat sheet](#cheat-sheet)

<a id="revise-first"></a>

## 2. Revise first

### Most repeated in your files

These appear in more than one independent list or project set. The two copies of the same list (`JS.txt` with `QnA.md`, and `basics.md` with `qna.md`) count as one.

| Question | Where it repeats |
|---|---|
| [SD-1](#sd-1) Two drivers accept the same order | All 3 project sets |
| [PD-3](#pd-3) Why sockets and Firebase together | 2 project sets |
| [PD-7](#pd-7) Roles, admin routes and socket security | 2 project sets |
| [PD-12](#pd-12) Refresh or lost internet mid-delivery | 2 project sets |
| [PD-10](#pd-10) Vendor signup to receiving orders | 2 project sets |
| [PD-11](#pd-11) Image and KYC uploads | 2 project sets |
| [NX-2](#nx-2) Server vs client rendering and caching | 2 project sets |
| [CS-74](#cs-74) Flexbox vs Grid | Frontend and Web Fundamentals |
| [CS-14](#cs-14) CSS specificity | Frontend and Web Fundamentals |
| [CS-83](#cs-83) Responsive layout | Frontend and Web Fundamentals |
| [HT-24](#ht-24) Semantic HTML and accessibility | Frontend and Web Fundamentals |
| [WB-13](#wb-13) Cookies vs web storage | Frontend and Web Fundamentals |
| [BE-23](#be-23) CORS | Frontend and Web Fundamentals |
| [AP-18](#ap-18) Core Web Vitals | Frontend and Web Fundamentals |
| [WB-16](#wb-16) Cross-browser compatibility | Frontend and Web Fundamentals |

### Most important for your profile

This list is my judgement for a fresher React, Next.js and NestJS role. It is not based on any company's record.

**JavaScript:** [JS-4](#js-4) event loop · [JS-3](#js-3) closures · [JS-6](#js-6) `this` · [JS-8](#js-8) promises and `async/await` · [JS-9](#js-9) `Promise.all` and others · [JS-10](#js-10) shallow vs deep copy · [JS-12](#js-12) write debounce

**React and Next.js:** [RE-5](#re-5) `useEffect` · [RE-8](#re-8) re-renders · [RE-2](#re-2) keys · [RE-16](#re-16) state mutation · [RE-7](#re-7) memoization · [RE-21](#re-21) server vs client state · [RE-25](#re-25) API calls and errors · [NX-1](#nx-1) why Next.js

**Backend:** [BE-5](#be-5) REST · [BE-14](#be-14) 400, 401, 403, 404 · [BE-20](#be-20) sessions vs JWT · [BE-22](#be-22) password hashing · [BE-24](#be-24) XSS and CSRF · [BE-10](#be-10) idempotent

**Database:** [DB-3](#db-3) SQL vs NoSQL · [DB-17](#db-17) joins · [DB-21](#db-21) second highest salary · [DB-26](#db-26) indexes · [DB-28](#db-28) transactions · [DB-27](#db-27) ACID

**Project:** [PD-2](#pd-2) why BullMQ · [PD-6](#pd-6) why WebSockets · [PD-9](#pd-9) schema and order lifecycle · [PD-13](#pd-13) failed jobs · [SD-4](#sd-4) crash between database and queue · [HR-1](#hr-1) your hardest bug

**If you have only two hours:** do the seven project rows in the first table, then the JavaScript and React lines above.

<a id="sec-js"></a>

## 3. JavaScript

<a id="js-1"></a>

### JS-1. `var` vs `let` vs `const`? (scope, hoisting, temporal dead zone)

`Frontend` · Sources: Q001, Q055

`var` is function-scoped and hoisted with the value `undefined`, so reading it early gives `undefined` instead of an error. `let` and `const` are block-scoped. They are hoisted too, but stay uninitialized until their line runs. That gap is the temporal dead zone, and reading them there throws a `ReferenceError`. `let` can be reassigned, `const` cannot. I use `const` by default, `let` when I must reassign, and I avoid `var`.

**Likely follow-ups**

- Can you change a `const` object? → Yes. Only the binding is fixed; its properties can still change. `Object.freeze` stops that, but only one level deep.
- What does a `setTimeout` inside a `for (var i...)` loop print? → The final value every time, because all callbacks share one `i`. With `let`, each iteration gets its own `i`.

<a id="js-2"></a>

### JS-2. What is hoisting?

`Frontend` · Sources: Q002, Q056

Before running code, JavaScript scans each scope and registers its declarations. Function declarations are ready with their full body, so you can call them before their line. `var` starts as `undefined`. `let`, `const` and `class` are registered but unusable until their line runs. A function stored in a variable follows the variable's rule, not the function rule.

**[CORRECTED]** The source says declarations are "moved to the top". Nothing moves; they are registered during the creation phase before execution.

**Likely follow-ups**

- What happens if you call `const add = () => {}` before its line? → `ReferenceError`, because `add` is in the temporal dead zone. With `var` it would be a `TypeError`, because `add` is `undefined`.

<a id="js-3"></a>

### JS-3. What is a closure? Give a real use case.

`Frontend` · Sources: Q003, Q057

A closure is a function that keeps access to variables from the scope where it was created, even after the outer function has finished. I use closures for private data, like a counter that only its own function can change, for debounce, which must remember its timer between calls, and for function factories.

```js
function createCounter() {
  let count = 0;          // private
  return () => ++count;
}
const next = createCounter();
next(); // 1
next(); // 2
```

**Likely follow-ups**

- Can closures cause memory leaks? → Yes, if a long-lived listener or timer keeps a reference to large data. Remove the listener or clear the timer.
- What is a stale closure in React? → An effect or callback that still sees old state because it was created in an earlier render. Fix the dependency array or use a functional update.

<a id="js-4"></a>

### JS-4. Explain the event loop: call stack, microtasks, macrotasks.

`Frontend` · Sources: Q004, Q058

JavaScript runs one thing at a time on the call stack. Slow work such as timers and network requests is handled outside the stack by Web APIs, and its callback goes into a queue when it is ready. Promise callbacks (and `queueMicrotask`) go to the microtask queue; `setTimeout`, `setInterval` and DOM events go to the macrotask queue. When the stack is empty, the loop drains all microtasks, then takes one macrotask, then drains microtasks again. That is why a resolved promise runs before `setTimeout(..., 0)`.

```js
console.log(1);
setTimeout(() => console.log(2), 0);
Promise.resolve().then(() => console.log(3));
console.log(4);
// 1, 4, 3, 2
```

**[CORRECTED]** The source lists UI rendering as a macrotask. Rendering is a separate step the browser may do after microtasks are drained. `setImmediate` is a Node.js API, not a browser one.

**Likely follow-ups**

- Can microtasks block the page? → Yes. If microtasks keep adding microtasks, the browser never reaches rendering or the next macrotask.
- What is `process.nextTick` in Node.js? → It runs before promise microtasks, right after the current operation finishes.

<a id="js-5"></a>

### JS-5. `==` vs `===`?

`Frontend` · Sources: Q005, Q059

`===` compares value and type with no conversion, so `'5' === 5` is false. `==` converts types first, so `'5' == 5` is true. I always use `===`. The one accepted exception is `x == null`, which checks for both `null` and `undefined`.

**Likely follow-ups**

- Is `NaN === NaN`? → No, it is false. Use `Number.isNaN()`.
- What does `[] == false` give? → `true`, because both sides are converted to `0`. It is a good reason to avoid `==`.

<a id="js-6"></a>

### JS-6. How does `this` work? Arrow vs regular functions?

`Frontend` · Sources: Q006, Q060

In a regular function, `this` depends on how the function is called. With `obj.fn()` it is `obj`. With a plain `fn()` it is `undefined` in strict mode. With `new` it is the new object, and with `call`, `apply` or `bind` it is whatever you pass. An arrow function has no `this` of its own. It uses the `this` of the place where it was written, and `call` or `bind` cannot change it.

**Likely follow-ups**

- Why does a method lose `this` when passed as a callback? → Only the function is passed, not the object. Use `bind` or wrap it in an arrow function.
- When should you not use an arrow function? → For object methods that need `this`, and for constructors, because arrows cannot be used with `new`.

<a id="js-7"></a>

### JS-7. `call`, `apply`, `bind`?

`Frontend` · Sources: Q007, Q061

All three set `this` for a function. `call` runs it now with separate arguments, `apply` runs it now with an array of arguments, and `bind` does not run it but returns a new function with `this` fixed. A simple way to remember: **a**pply takes an **a**rray, **b**ind is for later (**b**ack to you).

**Likely follow-ups**

- Is `apply` still needed? → Rarely. Spread does the same job: `fn(...args)`.
- Can you re-bind a bound function? → No. The first `bind` wins.

<a id="js-8"></a>

### JS-8. Promises vs `async/await`. How do you handle errors in each?

`Frontend` · Sources: Q008, Q062

`async/await` is built on promises and lets async code read like normal step-by-step code. With promises I handle errors using `.catch()` at the end of the chain. With `async/await` I wrap the awaited calls in `try/catch`. An `async` function always returns a promise, so the caller must also handle its rejection.

**Likely follow-ups**

- How do you run two requests in parallel with `await`? → `await Promise.all([a(), b()])`. Awaiting them one after another makes them sequential.
- What happens if you forget to handle a rejection? → You get an unhandled rejection. In modern Node.js it ends the process by default.

<a id="js-9"></a>

### JS-9. `Promise.all` vs `allSettled` vs `race` vs `any`?

`Frontend` · Sources: Q009, Q063

`Promise.all` waits for every promise and rejects as soon as one fails. `Promise.allSettled` waits for every promise and gives each one's `status` with its `value` or `reason`, so it never rejects. `Promise.race` settles with the first promise to finish, success or failure. `Promise.any` gives the first success and rejects with an `AggregateError` only if all fail.

**Likely follow-ups**

- Does `Promise.all` cancel the others when one fails? → No. They keep running; only the combined promise rejects early. Use `AbortController` to cancel requests.
- Where would you use each? → `all` for data you need together, `allSettled` for independent dashboard widgets, `race` for a timeout, `any` for the fastest mirror.

<a id="js-10"></a>

### JS-10. Shallow vs deep copy?

`Frontend` · Sources: Q010, Q064

A shallow copy copies only the top level, so nested objects are still shared with the original. Spread, `Object.assign` and `slice` are shallow. A deep copy duplicates every level. The built-in way is `structuredClone(obj)`, which handles dates, maps, sets and circular references. The older trick, `JSON.parse(JSON.stringify(obj))`, loses functions and `undefined`.

**[CORRECTED]** The source says `structuredClone` "doesn't clone functions" and that JSON "loses" dates. In fact `structuredClone` throws a `DataCloneError` on functions, and the JSON trick turns a `Date` into a string and a `Map` or `Set` into `{}`.

**Likely follow-ups**

- How do you update nested state in React? → Copy each level you change: `{ ...user, address: { ...user.address, city } }`.
- Why not deep copy everything? → It costs time and memory, and it creates new references that cause extra re-renders.

<a id="js-11"></a>

### JS-11. `map`, `filter`, `reduce`, `forEach`: differences?

`Frontend` · Sources: Q011, Q065

`map` changes each item and returns a new array of the same length. `filter` returns a new array with only the items that pass a test. `reduce` combines the array into one value, such as a total or an object. `forEach` just loops for side effects and returns `undefined`.

**Likely follow-ups**

- Can you stop a `forEach` early? → Not with `break`. Use `for...of`, `some` or `every`.
- Does `await` work inside `forEach`? → It does not wait. Use `for...of` for one at a time, or `Promise.all(arr.map(...))` for parallel.

<a id="js-12"></a>

### JS-12. Debounce vs throttle. Implement debounce.

`Frontend` · Sources: Q012, Q066

Debounce waits until the events stop for a set time, then runs once. It fits search boxes. Throttle runs at most once every set time while events keep coming. It fits scroll and location updates.

```js
function debounce(fn, delay) {
  let timerId;
  return function (...args) {
    clearTimeout(timerId);
    timerId = setTimeout(() => fn.apply(this, args), delay);
  };
}
```

**Likely follow-ups**

- Implement throttle. → Remember the last run time: `let last = 0; return (...a) => { const now = Date.now(); if (now - last >= wait) { last = now; fn(...a); } };`
- Why must debounce be kept stable in React? → A new debounced function on each render has a new timer, so it never debounces. Use `useRef`, `useMemo` or a `useDebounce` hook.

<a id="js-13"></a>

### JS-13. What is event delegation / bubbling / capturing?

`Frontend` · Sources: Q013, Q067

When you click an element, the event first travels down from the window to the target. That is capturing. Then it travels back up, which is bubbling, and listeners use this phase by default. Event delegation means putting one listener on the parent and using `event.target.closest(...)` to find which child was clicked. It uses fewer listeners and also works for children added later.

**Likely follow-ups**

- `stopPropagation` vs `preventDefault`? → The first stops the event from travelling further. The second stops the browser's default action, such as submitting a form.
- Do all events bubble? → No. `focus` and `blur` do not; `focusin` and `focusout` do.

<a id="js-14"></a>

### JS-14. `null` vs `undefined`?

`Frontend` · Sources: Q014, Q068

`undefined` means a value was never set: an unassigned variable, a missing argument or a missing property. `null` is something a developer sets on purpose to say "no value". Also, `typeof null` returns `'object'`, which is an old JavaScript bug.

**Likely follow-ups**

- `??` vs `||`? → `??` falls back only for `null` and `undefined`. `||` also falls back for `0`, `''` and `false`.
- How does JSON treat them? → `null` is kept. Object properties that are `undefined` are dropped.

<a id="js-15"></a>

### JS-15. What are prototypes and prototypal inheritance?

`Frontend` · Sources: Q015, Q069

Every object has a hidden link to another object called its prototype. When I read a property the object does not have, JavaScript looks on the prototype, then on that object's prototype, until it reaches `null`. That is the prototype chain, and it is how objects share methods. ES6 classes use the same system with cleaner syntax.

**Likely follow-ups**

- `__proto__` vs `prototype`? → `prototype` is a property on constructor functions. `__proto__` is an object's own link; use `Object.getPrototypeOf` to read it.
- Why put methods on the prototype? → All instances share one copy, which saves memory.

<a id="sec-ts"></a>

## 4. TypeScript

<a id="ts-1"></a>

### TS-1. TypeScript with React: typing props, generics, `interface` vs `type`?

`Frontend` · Sources: Q054, Q108

I describe props with a type, mark optional ones with `?`, and use unions for fixed choices such as `'primary' | 'secondary'`. Generics let a reusable component, like a select or table, work with any item type and stay type-safe. `interface` and `type` can both describe objects. `interface` can be merged and extended, and `type` can also express unions, tuples and intersections. I pick one style and stay consistent.

```tsx
type SelectProps<T> = {
  items: T[];
  getLabel: (item: T) => string;
  onSelect: (item: T) => void;
};

function Select<T>({ items, getLabel, onSelect }: SelectProps<T>) {
  return (
    <ul>
      {items.map((item) => (
        <li key={getLabel(item)}>
          <button onClick={() => onSelect(item)}>{getLabel(item)}</button>
        </li>
      ))}
    </ul>
  );
}
```

**Likely follow-ups**

- `any` vs `unknown`? → `any` turns checking off. `unknown` makes you check the type before using the value, so it is safer for API data.
- How do you type events and children? → `React.ChangeEvent<HTMLInputElement>` for an input change and `React.ReactNode` for children.
- Do types protect you at runtime? → No. They are removed at build time, so validate API input with something like Zod or class-validator.

<a id="sec-re"></a>

## 5. React

<a id="re-1"></a>

### RE-1. What is the virtual DOM and how does reconciliation work?

`Frontend` · Sources: Q016, Q070

The virtual DOM is a lightweight JavaScript description of the UI. When state or props change, React builds a new version, compares it with the old one, and updates only the parts of the real DOM that changed. That comparison is called reconciliation. React assumes that a different element type means a new subtree, and it uses `key` to match list items, which keeps the comparison fast.

**Likely follow-ups**

- Is the virtual DOM always faster? → No. A perfect manual DOM update can be faster. The benefit is writing simple declarative code with good performance.
- What is Fiber? → React's internal engine since version 16. It splits rendering into small units so work can be paused and prioritised.

<a id="re-2"></a>

### RE-2. Why do lists need `key`? Why is index as `key` risky?

`Frontend` · Sources: Q017, Q071

A key gives each list item a stable identity, so React knows which item was added, removed or moved. If I use the index and then insert or delete an item, the indexes shift, and React matches old state to the wrong item. For example, typed text can appear in the wrong row. I use a stable ID from the data. Index is fine only when the list never changes order.

**Likely follow-ups**

- Can you use `Math.random()` as a key? → No. The key changes every render, so React destroys and recreates every item.
- What else is `key` useful for? → Changing the key on a component resets its state, for example a form when the user ID changes.

<a id="re-3"></a>

### RE-3. Props vs state?

`Frontend` · Sources: Q018, Q072

Props are inputs from the parent, and the component must treat them as read-only. State is data the component owns and can update. Updating state triggers a re-render.

**Likely follow-ups**

- How does a child change parent data? → The parent passes a callback prop and the child calls it.
- Should you copy props into state? → Usually no, because the copy goes out of date. Calculate from props during render.

<a id="re-4"></a>

### RE-4. Controlled vs uncontrolled components?

`Frontend` · Sources: Q019, Q073

In a controlled input, React state holds the value through `value` and `onChange`, so I can validate or format while the user types. In an uncontrolled input, the DOM holds the value and I read it with a ref or `FormData` on submit. Uncontrolled is simpler and causes fewer re-renders.

**Likely follow-ups**

- Which does React Hook Form use? → Mainly uncontrolled inputs, which is why it re-renders less.
- Is a file input controlled or uncontrolled? → Always uncontrolled, because its value is read-only for scripts.

<a id="re-5"></a>

### RE-5. Explain `useEffect` and its dependency array. What does the cleanup function do?

`Frontend` · Sources: Q020, Q074

`useEffect` syncs a component with something outside React, such as an API, a timer or a socket. It runs after render. With no array it runs after every render, with an empty array it runs after the first mount, and with values it runs when one of them changes. The cleanup function runs before the effect runs again and on unmount. I use it to clear timers, close sockets and abort requests.

```jsx
useEffect(() => {
  const controller = new AbortController();
  fetch(`/api/users/${id}`, { signal: controller.signal })
    .then((r) => r.json())
    .then(setUser)
    .catch((e) => { if (e.name !== 'AbortError') setError(e); });
  return () => controller.abort();
}, [id]);
```

**Likely follow-ups**

- Why does my effect run twice in development? → Strict Mode mounts, cleans up and mounts again to expose missing cleanup. It does not happen in production.
- When should you not use an effect? → For values you can calculate during render, or for logic that belongs in an event handler.
- `useEffect` vs `useLayoutEffect`? → `useLayoutEffect` runs before the browser paints. Use it only to measure or adjust layout without flicker.

<a id="re-6"></a>

### RE-6. `useState` vs `useRef`?

`Frontend` · Sources: Q021, Q075

Both keep a value between renders. Updating state re-renders the component, but changing `ref.current` does not. I use state for anything shown on screen, and refs for DOM elements and values like timer IDs.

**Likely follow-ups**

- Why is state still old right after calling `setState`? → The current render has a fixed snapshot. The new value appears in the next render.
- When do you use `setCount(c => c + 1)`? → When the new value depends on the previous one, especially with several updates together.

<a id="re-7"></a>

### RE-7. `useMemo` vs `useCallback` vs `React.memo`, and when not to use them?

`Frontend` · Sources: Q022, Q076

`React.memo` skips re-rendering a component when its props are the same. `useMemo` caches a calculated value. `useCallback` caches a function, mainly so a memoized child does not get a new function each time. I do not add them everywhere, because they cost memory and comparisons. I measure with the Profiler first.

**Likely follow-ups**

- Why is my `React.memo` component still re-rendering? → It probably receives a new object, array, function or JSX child on each render, or it reads a context that changed.
- Does React Compiler change this? → Yes. It adds memoization at build time, so much manual memoization becomes unnecessary.

<a id="re-8"></a>

### RE-8. What causes a component to re-render?

`Frontend` · Sources: Q023, Q077

Three things: its own state changes, its parent re-renders, or a context it reads changes. State inside a custom hook counts as the component's own state. A prop change alone is not a separate trigger; props change because the parent re-rendered.

**Likely follow-ups**

- Does a re-render always update the DOM? → No. React may re-render, find no difference and leave the DOM alone.
- How do you stop a child re-rendering with its parent? → Wrap it in `React.memo` with stable props, or pass it as `children`.

<a id="re-9"></a>

### RE-9. What is prop drilling and how do you avoid it?

`Frontend` · Sources: Q024, Q078

Prop drilling is passing a prop through components that do not need it, just to reach a deep child. I first try composition, which means passing the ready-made element as `children`. For data like theme or the logged-in user I use Context. For complex shared state I use a library such as Zustand or Redux Toolkit.

**Likely follow-ups**

- Is prop drilling always bad? → No. One or two levels are fine and easy to trace.

<a id="re-10"></a>

### RE-10. Context API: when is it a bad fit?

`Frontend` · Sources: Q025, Q079

It is a bad fit when the value changes often, such as typing or live positions. Every component that reads the context re-renders when the value changes, even if it uses only one field. I split the context, memoize the value, or use a store like Zustand that lets a component subscribe to one field.

**Likely follow-ups**

- Is Context a state manager? → No. It only passes a value down. The state still lives in `useState` or `useReducer`.

<a id="re-11"></a>

### RE-11. What are custom hooks? Give one you've written.

`Frontend` · Sources: Q026, Q080

A custom hook is a function whose name starts with `use` and that uses other hooks. It lets components share logic, but each component still gets its own state. A common example is `useDebounce`, which I would use so that search calls the API only after the user stops typing. Others are `useLocalStorage` and `useFetch`.

```js
function useDebounce(value, delay = 300) {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(id);
  }, [value, delay]);
  return debounced;
}
```

**Likely follow-ups**

- Do two components using the same hook share state? → No. Each call has separate state. Use Context or a store to share it.
- Which one did you write yourself? → Prepare a real one from your project, for example a socket or location hook, and say which problem it solved.

<a id="re-12"></a>

### RE-12. Rules of hooks, and why do they exist?

`Frontend` · Sources: Q027, Q081

Call hooks only at the top level, never inside loops, conditions or nested functions, and call them only from React components or custom hooks. React identifies each hook by its call order. If a condition skips one, the order shifts and state goes to the wrong hook.

**Likely follow-ups**

- How do you run an effect conditionally? → Put the condition inside the effect, not around it.
- Is there an exception? → React 19's `use()` can be called inside conditions and loops.

<a id="re-13"></a>

### RE-13. What are error boundaries?

`Frontend` · Sources: Q028, Q082

An error boundary is a component that catches errors thrown while its children render and shows a fallback instead of a blank page. It must be a class with `getDerivedStateFromError` or `componentDidCatch`, so most teams use the `react-error-boundary` library. It does not catch errors in event handlers, async code, server rendering or in the boundary itself.

**Likely follow-ups**

- How do you handle errors in event handlers? → Use `try/catch` and set error state.
- What is the Next.js version? → An `error.tsx` file in a route folder, which acts as an error boundary for that route.

<a id="re-14"></a>

### RE-14. What is lifting state up?

`Frontend` · Sources: Q029, Q083

When two components need the same data, I move the state to their closest common parent and pass the value and the setter down as props. Both then stay in sync because there is one source of truth.

**Likely follow-ups**

- What is the downside? → The parent and all its children re-render on each change, and it can lead to prop drilling. Keep state as low as possible.

<a id="re-15"></a>

### RE-15. React 18/19 features: batching, `useTransition`, `Suspense`, Server Components?

`Frontend` · Sources: Q030, Q084

Automatic batching groups several state updates into one re-render, even inside promises and timers. `useTransition` marks an update as non-urgent, so typing stays smooth while a big list filters, and it gives an `isPending` flag. `Suspense` shows a fallback while code or data loads. Server Components run only on the server and send no JavaScript for themselves to the browser. React 19 also adds `useActionState`, `useOptimistic` and `use()`.

**[CORRECTED]** The source lists "automatic compiler optimizations" as part of React 19. React Compiler is a separate build tool that you turn on yourself.

**Likely follow-ups**

- `useTransition` vs `useDeferredValue`? → Use the first when you control the state update, the second when you only receive the value.
- Can a Server Component use `useState`? → No. It has no state, effects or browser events. Move that part to a Client Component.

<a id="re-16"></a>

### RE-16. Why shouldn't you mutate state directly?

`Frontend` · Sources: Q031, Q085

React compares the old and new state by reference. If I push into the same array and set it again, the reference is unchanged, so React may skip the re-render. It also breaks `React.memo` and effect dependencies. I always create a new array or object: `setItems([...items, item])`.

**Likely follow-ups**

- How do you remove or update an item? → `items.filter(i => i.id !== id)` and `items.map(i => i.id === id ? { ...i, done: true } : i)`.
- How does Redux Toolkit allow mutation syntax? → It uses Immer, which turns the changes into a new immutable copy.

<a id="re-17"></a>

### RE-17. How do you design a reusable component library?

`Frontend` · Sources: Q032, Q086

I keep the props consistent, such as `variant`, `size` and `disabled`, and pass other native attributes through. I prefer composition over many boolean props, use design tokens for colours and spacing, and build in accessibility: keyboard support, focus and labels. I document the components in Storybook and test their behaviour.

**[CORRECTED]** The source recommends `forwardRef`. In React 19, function components receive `ref` as a normal prop, so `forwardRef` is needed only for older versions.

**Likely follow-ups**

- How do you handle variants cleanly? → A small variant map or a tool like `cva`, with typed options.
- Build or use a library? → Start from accessible primitives such as Radix UI or React Aria and style them, because dialogs and menus are hard to get right.

<a id="re-18"></a>

### RE-18. Composition vs configuration (many props vs `children`/slots)?

`Frontend` · Sources: Q033, Q087

Configuration means controlling a component with many props. It is quick at first but becomes hard to manage. Composition means passing content through `children` or slots, which is more flexible. I use composition for containers like cards and modals, and simple props for small choices like size.

**Likely follow-ups**

- What is a compound component? → Related parts that work together, such as `<Tabs>`, `<Tabs.List>` and `<Tabs.Panel>`, usually sharing state through Context.

<a id="re-19"></a>

### RE-19. How do you structure folders in a medium-to-large React app?

`Frontend` · Sources: Q034, Q088

I group code by feature, not by file type. Each feature folder, such as `auth` or `orders`, holds its own components, hooks, API calls and types. Only truly shared code goes into common `components`, `hooks` and `lib` folders. Related code stays together, and a feature is easy to change or remove.

**Likely follow-ups**

- How do you stop features depending on each other? → Import only through each feature's public `index` file and enforce it with a lint rule.

<a id="re-20"></a>

### RE-20. State management: when would you use Redux Toolkit, Zustand, or React Query?

`Frontend` · Sources: Q035, Q089

I use React Query for data from the server, because it handles caching, refetching and retries. I use Zustand for small shared client state, such as a cart or a modal. I choose Redux Toolkit for a large app with complex client state, where a strict pattern and good DevTools help a bigger team. Local state stays in `useState`.

**Likely follow-ups**

- Can you use React Query and Zustand together? → Yes, and it is common: one for server data, one for UI state.

<a id="re-21"></a>

### RE-21. Server state vs client state?

`Frontend` · Sources: Q036, Q090

Server state belongs to the backend, arrives asynchronously and can go out of date, such as an order list. Client state lives only in the browser, such as an open modal or a selected tab. I use React Query or SWR for the first, and `useState`, Context or Zustand for the second.

**Likely follow-ups**

- What is stale-while-revalidate? → Show the cached data immediately and refresh it in the background.
- How do you refresh data after a mutation? → Invalidate the related query, or update the cache optimistically and roll back on error.

<a id="re-22"></a>

### RE-22. How do you find and fix a slow React component?

`Frontend` · Sources: Q038, Q092

I measure first with the React DevTools Profiler to see what rendered, how long it took and why. Then I fix the real cause: move state closer to where it is used, pass heavy parts as `children`, memoize expensive work, virtualize long lists and debounce fast input. Then I measure again to confirm.

**Likely follow-ups**

- What if rendering is fast but the page is slow? → Check the network, bundle size and long tasks in the Chrome Performance panel.

<a id="re-23"></a>

### RE-23. Code splitting and lazy loading: `React.lazy` + `Suspense`?

`Frontend` · Sources: Q039, Q093

Code splitting breaks one big bundle into smaller files that load when needed. `React.lazy` loads a component on demand, and `Suspense` shows a fallback while it loads. I use it for routes and heavy parts such as charts or editors.

```jsx
const HeavyChart = React.lazy(() => import('./HeavyChart'));

<Suspense fallback={<Spinner />}>
  <HeavyChart />
</Suspense>
```

**Likely follow-ups**

- What if the chunk fails to load? → Wrap it in an error boundary with a retry button.
- What is the Next.js equivalent? → Routes are split automatically, and `next/dynamic` handles single components.

<a id="re-24"></a>

### RE-24. How do you render a list of 10,000 items?

`Frontend` · Sources: Q040, Q094

I use virtualization with TanStack Virtual or react-window. Only the visible rows plus a small buffer exist in the DOM, and they change as the user scrolls. I also paginate on the server, so the browser does not download everything at once.

**Likely follow-ups**

- What are the downsides? → Browser find-in-page misses hidden rows, variable heights are harder, and accessibility needs care.

<a id="re-25"></a>

### RE-25. How do you call APIs and handle loading/error states?

`Frontend` · Sources: Q051, Q105

In a real app I use React Query, which gives me data, loading and error states plus caching and retries. With plain `fetch` I track loading and error myself, check `res.ok` because `fetch` does not reject on 404 or 500, and abort the request on cleanup. The UI should handle four states: loading, error, empty and success.

**Likely follow-ups**

- How do you avoid a race when the user types fast? → Abort the previous request or ignore its response, and debounce the input.
- Axios vs fetch? → Axios rejects on 4xx and 5xx, parses JSON and has interceptors. `fetch` is built in and needs no dependency.

<a id="re-26"></a>

### RE-26. How do you test React components?

`Frontend` · Sources: Q052, Q106

I use Jest or Vitest with React Testing Library. I test what the user sees and does: find elements by role or label, click or type with `userEvent`, and check the result. I do not test internal state. I mock API calls at the network level with MSW.

**Likely follow-ups**

- `getBy` vs `queryBy` vs `findBy`? → `getBy` throws if missing, `queryBy` returns `null`, and `findBy` waits for async content.
- What do you test end to end? → A few critical flows such as login and checkout, with Playwright or Cypress.

<a id="sec-nx"></a>

## 6. Next.js

<a id="nx-1"></a>

### NX-1. What does Next.js add over plain React?

`Frontend` · Sources: Q050, Q104

React is a UI library. Next.js is a full framework on top of it. It adds file-based routing with layouts, server rendering, static generation and incremental regeneration, Server Components, backend code through Route Handlers and Server Actions, and built-in image, font and metadata support. The main gains are faster first load and better SEO.

**Likely follow-ups**

- SSR vs SSG vs ISR? → SSR builds HTML on each request, SSG at build time, and ISR serves static HTML and refreshes it after a set time or on demand.
- When would you not use Next.js? → For an internal dashboard behind login, where SEO does not matter, a plain Vite app can be simpler.

<a id="nx-2"></a>

### NX-2. In Next.js, how did you split server rendering, client rendering and caching across the User storefront and the live Vendor, Driver and Admin dashboards?

`Full-Stack` · Sources: Q725, Q736

**[ADDED]** The rule is: server by default, client only where there is interaction or live data. Storefront pages, such as restaurant lists and menus, suit Server Components because they need SEO and fast loading, and they can be cached and revalidated when a menu changes. Parts that use state, clicks, maps or sockets are Client Components. Live dashboards load the first data on the server or through an API, then update through sockets and React Query. Order and user-specific data should not be put in a shared cache.

**Check against your project:** name one page you made a Server Component and one you made a Client Component, and why.

**Also asked as:** In Next.js, how did you decide which pages or components should be Server Components (SSR) versus Client Components ("use client") across your panels? / How did you split Server-Side Rendering (SSR), Client-Side Rendering (CSR), and caching across the User storefront versus the live Vendor/Admin dashboards?

**Likely follow-ups**

- Does `"use client"` mean it runs only in the browser? → No. Client Components are also rendered to HTML on the server for the first load, then hydrated.
- How do you clear a cached menu after an edit? → Call `revalidateTag` or `revalidatePath` in the update action.
- How do you pass server data to a client component? → As serializable props. Keep the client part as small as possible.

<a id="nx-3"></a>

### NX-3. In Next.js, did you run into any hydration errors or caching issues with live order data?

`Full-Stack` · Sources: Q714

**[ADDED]** A hydration error happens when the server HTML and the first browser render are different. Common causes are dates, random values, `localStorage` and live data that changed in between. The fix is to render the same initial data on both sides and connect the socket inside `useEffect`. For caching, live order data should be fetched with `cache: 'no-store'` so users do not see an old status.

**Check against your project:** say "yes" only if it really happened, and describe the actual error. If it did not, say how you avoided it.

**Likely follow-ups**

- When is `suppressHydrationWarning` fine? → For one small unavoidable difference, such as a timestamp. It hides the warning; it does not fix a real mismatch.
- Does Next.js cache `fetch` by default? → It depends on the version. Version 14 cached by default in the App Router; from version 15, `fetch` is not cached unless you ask for it. Know which version you used.

<a id="sec-ht"></a>

## 7. HTML

<a id="ht-1"></a>

### HT-1. What is HTML?

`Web Fundamentals` · Sources: Q109, Q409

HTML stands for HyperText Markup Language. It gives a web page its structure: headings, paragraphs, links, images and forms. CSS styles it and JavaScript makes it interactive. Memory hook: HTML is the **skeleton** of the page.

**Likely follow-ups**

- What does "HyperText" mean? → Text with links to other pages.

<a id="ht-2"></a>

### HT-2. Is HTML a programming language? Why or why not?

`Web Fundamentals` · Sources: Q110, Q410

No, it is a markup language. It describes structure and content and has no variables, conditions or loops.

**Likely follow-ups**

- Is CSS a programming language? → No, it is a style sheet language, although it has variables and functions like `calc()`.

<a id="ht-3"></a>

### HT-3. What is the difference between a tag, an element and an attribute?

`Web Fundamentals` · Sources: Q111, Q411

A tag is the marker, like `<p>`. An element is the whole thing: opening tag, content and closing tag. An attribute is extra information inside the opening tag, like `href` in `<a href="...">`.

**Likely follow-ups**

- Do all elements have a closing tag? → No. Void elements such as `<img>` do not.

<a id="ht-4"></a>

### HT-4. Explain the basic structure of an HTML document.

`Web Fundamentals` · Sources: Q112, Q412

It starts with the doctype, then an `<html>` element with a `lang`. Inside it, `<head>` holds information about the page and `<body>` holds the visible content.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Page</title>
  </head>
  <body><!-- visible content --></body>
</html>
```

**Likely follow-ups**

- Where do you put scripts? → In `<head>` with `defer`, so they download in parallel and run after the HTML is parsed.
- `defer` vs `async`? → `defer` keeps order and waits for parsing. `async` runs as soon as it downloads, in any order.

<a id="ht-5"></a>

### HT-5. What is `<!DOCTYPE html>`, why is it used, and what happens if you omit it?

`Web Fundamentals` · Sources: Q113, Q413, Q114, Q414

It tells the browser to use standards mode, so the page follows modern rules. Without it, the browser uses quirks mode, which copies old browser behaviour and can break layouts and box sizes.

**Also asked as:** What is `<!DOCTYPE html>` and why is it used? / What happens if you omit the DOCTYPE?

**Likely follow-ups**

- Is the doctype an HTML tag? → No, it is an instruction to the browser.

<a id="ht-6"></a>

### HT-6. What is the difference between `<head>` and `<body>`?

`Web Fundamentals` · Sources: Q115, Q415

`<head>` holds information about the page, such as the title, meta tags and stylesheets. `<body>` holds everything the user sees and uses.

**Likely follow-ups**

- Is anything from `<head>` visible? → The title appears in the browser tab, not on the page itself.

<a id="ht-7"></a>

### HT-7. What goes inside the `<head>` tag?

`Web Fundamentals` · Sources: Q116, Q416

The title, meta tags, stylesheet and favicon links, scripts (usually with `defer`), and `<style>` blocks if needed.

**Likely follow-ups**

- Which tags would you never forget? → Charset, viewport, title and meta description.

<a id="ht-8"></a>

### HT-8. What is the purpose of the `<title>` tag?

`Web Fundamentals` · Sources: Q117, Q417

It sets the text in the browser tab, the bookmark name and usually the headline in search results. Screen readers also read it first when a page opens.

**Likely follow-ups**

- What makes a good title? → Unique per page, specific and short, about 50 to 60 characters.

<a id="ht-9"></a>

### HT-9. What are meta tags?

`Web Fundamentals` · Sources: Q118, Q418

They give browsers, search engines and social sites information about the page, such as the character set, viewport and description.

**Likely follow-ups**

- Does the `keywords` meta tag help SEO? → No, Google ignores it.

<a id="ht-10"></a>

### HT-10. What does `<meta charset="UTF-8">` do?

`Web Fundamentals` · Sources: Q119, Q419

It tells the browser to read the file as UTF-8, which covers nearly all languages and emojis. Without it, some characters may appear as broken symbols.

**Likely follow-ups**

- Where should it go? → As early as possible in `<head>`, within the first 1024 bytes.

<a id="ht-11"></a>

### HT-11. What does the viewport meta tag do?

`Web Fundamentals` · Sources: Q120, Q420

It tells mobile browsers to use the real device width instead of showing a zoomed-out desktop page. Without it, my mobile media queries would not work as expected.

**Likely follow-ups**

- Why avoid `user-scalable=no`? → It stops people with low vision from zooming in.

<a id="ht-12"></a>

### HT-12. What is the `lang` attribute and why does it matter?

`Web Fundamentals` · Sources: Q121, Q421

`<html lang="en">` states the page language. Screen readers use it to choose the right pronunciation, and browsers use it for translation.

**Likely follow-ups**

- Can you use it on other elements? → Yes, for a phrase in another language: `<span lang="hi">`.

<a id="ht-13"></a>

### HT-13. What are void (self-closing) elements? Give examples.

`Web Fundamentals` · Sources: Q122, Q422

They are elements that cannot have content, so they have no closing tag. Examples are `<img>`, `<br>`, `<hr>`, `<input>`, `<meta>` and `<link>`.

**Likely follow-ups**

- Is the slash in `<br />` required? → Not in HTML. It is required in JSX.

<a id="ht-14"></a>

### HT-14. What is the difference between `<div>` and `<span>`?

`Web Fundamentals` · Sources: Q124, Q424

Both are generic containers with no meaning. `<div>` is block-level, for grouping sections. `<span>` is inline, for part of a line of text.

**Likely follow-ups**

- Can you put a `<div>` inside a `<p>`? → No. The browser closes the paragraph early. In React this can cause a hydration error.

<a id="ht-15"></a>

### HT-15. What is the difference between `id` and `class`?

`Web Fundamentals` · Sources: Q125, Q425, Q204, Q504

An `id` must be unique on the page, while a `class` can be reused on many elements. In CSS an ID selector is much stronger than a class, so it is hard to override. I use classes for styling and IDs for labels, page links and scripts.

**Also asked as:** What is the difference between class and ID selectors?

**Likely follow-ups**

- Can one element have several classes? → Yes, separated by spaces. It can have only one `id`.

<a id="ht-16"></a>

### HT-16. What are global attributes?

`Web Fundamentals` · Sources: Q126, Q426

Attributes that work on every HTML element, such as `id`, `class`, `style`, `title`, `hidden`, `tabindex`, `lang` and `data-*`.

**Likely follow-ups**

- What does `hidden` do? → It hides the element from the page and from screen readers.

<a id="ht-17"></a>

### HT-17. What are `data-*` attributes?

`Web Fundamentals` · Sources: Q127, Q427

Custom attributes for storing small pieces of data on an element, like `data-user-id="42"`. JavaScript reads it with `element.dataset.userId`.

**Likely follow-ups**

- Should you store secrets there? → No. Anyone can see them in the page source.

<a id="ht-18"></a>

### HT-18. How do you write comments in HTML?

`Web Fundamentals` · Sources: Q128, Q428

Like this: `<!-- comment -->`. The browser does not show it, but anyone can read it in the page source.

**Likely follow-ups**

- How do you comment in JSX? → `{/* comment */}`.

<a id="ht-19"></a>

### HT-19. What are HTML entities? When do you need them?

`Web Fundamentals` · Sources: Q129, Q429

They are codes for characters that have a special meaning in HTML or are hard to type, such as `&lt;` for `<`, `&amp;` for `&` and `&nbsp;` for a non-breaking space.

**Likely follow-ups**

- How do they relate to security? → Escaping user input into entities stops it from running as HTML, which helps prevent XSS.

<a id="ht-20"></a>

### HT-20. What is the difference between `<br>` and `<hr>`?

`Web Fundamentals` · Sources: Q130, Q430

`<br>` breaks a line inside text. `<hr>` marks a change of topic and is shown as a horizontal line.

**Likely follow-ups**

- Should you use `<br>` for spacing? → No, use CSS margin.

<a id="ht-21"></a>

### HT-21. What is the difference between HTML and XHTML?

`Web Fundamentals` · Sources: Q131, Q431

HTML is forgiving, so browsers fix small mistakes. XHTML follows strict XML rules: lowercase tags, everything closed and all attributes quoted.

**Likely follow-ups**

- Is XHTML still used? → Rarely. HTML5 replaced it for new sites.

<a id="ht-22"></a>

### HT-22. What is new in HTML5?

`Web Fundamentals` · Sources: Q132, Q432

Semantic tags like `<header>` and `<article>`, built-in audio and video, `<canvas>`, new input types like `email` and `date`, and browser features such as web storage.

**Likely follow-ups**

- What did `<video>` replace? → Plugins such as Flash.

<a id="ht-23"></a>

### HT-23. What is the correct way to nest elements?

`Web Fundamentals` · Sources: Q133, Q433

The last tag opened must be the first one closed: `<p><strong>Text</strong></p>`.

**Likely follow-ups**

- Name an invalid nesting. → A button inside a link, or a `<div>` inside a `<p>`.

<a id="ht-24"></a>

### HT-24. What is semantic HTML, how does it differ from non-semantic HTML, and why does accessibility matter?

`Frontend` `Web Fundamentals` · Sources: Q047, Q101, Q134, Q434, Q135, Q435, Q136, Q436

Semantic HTML uses tags that describe their content, such as `<nav>`, `<main>`, `<article>` and `<button>`. Tags like `<div>` and `<span>` say nothing about their content. Semantic tags help screen reader users move around the page, help search engines understand it, and make the code easier to read. Accessibility matters because people with disabilities must be able to use the product, and in many places it is a legal requirement.

**Also asked as:** What is semantic HTML and why does accessibility matter? / What is semantic HTML? / Why are semantic tags important? / What is the difference between semantic and non-semantic elements?

**Likely follow-ups**

- Why not use a `<div>` as a button? → You lose keyboard focus, Enter and Space support, and the button role. `<button>` gives all of these for free.

<a id="ht-25"></a>

### HT-25. When do you use `<header>`?

`Web Fundamentals` · Sources: Q137, Q437

For the introduction of a page or an article: logo, title, navigation or search.

**Likely follow-ups**

- Can a page have more than one? → Yes. Each `<article>` can have its own header.
- `<header>` vs `<head>`? → `<header>` is visible content; `<head>` is page information.

<a id="ht-26"></a>

### HT-26. When do you use `<footer>`?

`Web Fundamentals` · Sources: Q138, Q438

For closing information of a page or section, such as copyright, contact links or the author.

**Likely follow-ups**

- Must it be at the bottom of the page? → No. An article can have its own footer.

<a id="ht-27"></a>

### HT-27. What is the `<nav>` element for?

`Web Fundamentals` · Sources: Q139, Q439

For main groups of navigation links, such as the main menu or breadcrumbs. Not every link needs it.

**Likely follow-ups**

- What if there are two `<nav>` elements? → Give each an `aria-label` so screen readers can tell them apart.

<a id="ht-28"></a>

### HT-28. What is the `<main>` element? How many can be visible on a page?

`Web Fundamentals` · Sources: Q140, Q440

It wraps the main content that is unique to the page, without the header, sidebar or footer. Only one should be visible at a time.

**Likely follow-ups**

- What is a skip link? → A hidden link at the top that lets keyboard users jump straight to `<main>`.

<a id="ht-29"></a>

### HT-29. What is the difference between `<section>` and `<article>`?

`Web Fundamentals` · Sources: Q141, Q441

An `<article>` makes sense on its own, like a blog post or a product card. A `<section>` is a themed part of a larger page, usually with a heading.

**Likely follow-ups**

- Can you nest them? → Yes. An article can have sections, and a section can hold several articles.

<a id="ht-30"></a>

### HT-30. When would you use `<div>` instead of `<section>`?

`Web Fundamentals` · Sources: Q142, Q442

When I need a wrapper only for styling or layout and the content has no theme or heading of its own.

**Likely follow-ups**

- How do you decide quickly? → If it would have a heading, use `<section>`. If not, use `<div>`.

<a id="ht-31"></a>

### HT-31. What is `<aside>` used for?

`Web Fundamentals` · Sources: Q143, Q443

For content that is related but not essential, such as a sidebar, related links or a callout.

**Likely follow-ups**

- Would you use it for ads? → Yes, that is a common use.

<a id="ht-32"></a>

### HT-32. What are `<figure>` and `<figcaption>`?

`Web Fundamentals` · Sources: Q144, Q444

`<figure>` wraps content such as an image, chart or code block, and `<figcaption>` gives it a caption.

**Likely follow-ups**

- Does a caption replace `alt`? → No. `alt` describes the image; the caption adds context for everyone.

<a id="ht-33"></a>

### HT-33. When should you use `<strong>` and `<em>` over `<b>` and `<i>`?

`Web Fundamentals` · Sources: Q145, Q445

I use `<strong>` for importance and `<em>` for emphasis, because they carry meaning. `<b>` and `<i>` only change the look or mark text such as a product name or foreign term.

**Likely follow-ups**

- What if you only want bold text? → Use CSS `font-weight`.

<a id="ht-34"></a>

### HT-34. How should headings `<h1>` to `<h6>` be structured?

`Web Fundamentals` · Sources: Q146, Q446

Like a book outline: `<h1>` for the page topic, `<h2>` for sections and `<h3>` inside them, without skipping levels. I choose the level by meaning, not size.

**Likely follow-ups**

- Why does order matter? → Many screen reader users jump from heading to heading.

<a id="ht-35"></a>

### HT-35. Can a page have multiple `<h1>` tags?

`Web Fundamentals` · Sources: Q147, Q447

It is valid HTML, but one per page is the best practice because it makes the main topic clear.

**Likely follow-ups**

- Does it hurt SEO? → Google says it can handle several, but one is clearer for users.

<a id="ht-36"></a>

### HT-36. What is the `<time>` element?

`Web Fundamentals` · Sources: Q148, Q448

It marks a date or time and gives machines a standard value: `<time datetime="2026-12-13">13 December</time>`.

**Likely follow-ups**

- Why use it? → Search engines and tools can read the exact date whatever the display format.

<a id="ht-37"></a>

### HT-37. What is the difference between `<blockquote>` and `<q>`?

`Web Fundamentals` · Sources: Q149, Q449

`<blockquote>` is for a long quote in its own block. `<q>` is for a short quote inside a sentence, and the browser adds the quotation marks.

**Likely follow-ups**

- What does the `cite` attribute do? → It stores the source URL. It is not shown to the user.

<a id="ht-38"></a>

### HT-38. What are `<details>` and `<summary>`?

`Web Fundamentals` · Sources: Q150, Q450

They make a built-in expand and collapse section without JavaScript. `<summary>` is the clickable title, and the rest of `<details>` opens under it.

**Likely follow-ups**

- How do you make it open at first? → Add the `open` attribute.

<a id="ht-39"></a>

### HT-39. What is the `<address>` element for?

`Web Fundamentals` · Sources: Q151, Q451

For contact details of the author or owner of the page or article.

**Likely follow-ups**

- Should you use it for any postal address? → No, only for contact information about the page or article owner.

<a id="ht-40"></a>

### HT-40. What is the difference between `<code>` and `<pre>`?

`Web Fundamentals` · Sources: Q152, Q452

`<code>` marks text as code, usually inline. `<pre>` keeps spaces and line breaks. For a code block I put `<code>` inside `<pre>`.

**Likely follow-ups**

- How do you show HTML tags in a code block? → Escape them with entities such as `&lt;`.

<a id="ht-41"></a>

### HT-41. What is the `<mark>` element?

`Web Fundamentals` · Sources: Q153, Q453

It highlights text that is relevant right now, such as the matched word in search results.

**Likely follow-ups**

- `<mark>` vs `<strong>`? → `<mark>` means relevant, `<strong>` means important.

<a id="ht-42"></a>

### HT-42. How do you create a hyperlink?

`Web Fundamentals` · Sources: Q154, Q454

With an anchor tag and `href`: `<a href="https://example.com">Visit</a>`.

**Likely follow-ups**

- Link or button? → A link goes somewhere; a button does something.
- What does Next.js use? → `<Link>`, which navigates without a full page reload and can prefetch.

<a id="ht-43"></a>

### HT-43. What is the difference between absolute and relative URLs?

`Web Fundamentals` · Sources: Q155, Q455

An absolute URL has the full address with protocol and domain. A relative URL depends on the current location: `./img.png` starts from the current page's folder.

**[CORRECTED]** The source calls `/about.html` relative to the current file. A leading `/` means it starts from the site root.

**Likely follow-ups**

- Which would you use inside your own site? → Relative or root-relative, so links work on localhost, staging and production.

<a id="ht-44"></a>

### HT-44. What does `target="_blank"` do?

`Web Fundamentals` · Sources: Q156, Q456

It opens the link in a new tab or window.

**Likely follow-ups**

- When should you use it? → Rarely, for example when leaving a half-filled form. Tell the user it opens a new tab.

<a id="ht-45"></a>

### HT-45. Why use `rel="noopener noreferrer"`?

`Web Fundamentals` · Sources: Q157, Q457

`noopener` stops the new page from controlling my page through `window.opener`, which prevents a trick called tabnabbing. `noreferrer` also hides the address the user came from.

**Likely follow-ups**

- Is it still needed? → Modern browsers apply `noopener` to `target="_blank"` by default. Adding it still protects older browsers.

<a id="ht-46"></a>

### HT-46. How do you link to a section on the same page?

`Web Fundamentals` · Sources: Q158, Q458

Give the section an `id` and link to it with a hash: `<a href="#pricing">Pricing</a>`.

**Likely follow-ups**

- How do you scroll smoothly and clear a sticky header? → `scroll-behavior: smooth` and `scroll-margin-top`.

<a id="ht-47"></a>

### HT-47. How do you create email and phone links?

`Web Fundamentals` · Sources: Q159, Q459

Use `mailto:` and `tel:`: `<a href="mailto:hi@site.com">` and `<a href="tel:+911234567890">`.

**Likely follow-ups**

- Can you prefill the subject? → Yes: `mailto:hi@site.com?subject=Hello`.

<a id="ht-48"></a>

### HT-48. What is the difference between `<a>` and `<link>`?

`Web Fundamentals` · Sources: Q160, Q460

`<a>` is a clickable link for users. `<link>` goes in `<head>` and connects a resource such as a stylesheet or favicon.

**Likely follow-ups**

- What else can `<link>` do? → Preload a font or set the canonical URL.

<a id="ht-49"></a>

### HT-49. Why is the `alt` attribute important?

`Web Fundamentals` · Sources: Q161, Q461

Screen readers read it aloud, it appears if the image fails to load, and search engines use it to understand the image.

**Likely follow-ups**

- What makes good alt text? → Describe the purpose briefly. Do not start with "image of".

<a id="ht-50"></a>

### HT-50. When should `alt` be left empty?

`Web Fundamentals` · Sources: Q162, Q462

When the image is only decoration. `alt=""` tells screen readers to skip it. If I leave the attribute out completely, some screen readers read the file name.

**Likely follow-ups**

- What about an icon inside a button? → If there is no visible text, the button needs a name, for example with `aria-label`.

<a id="ht-51"></a>

### HT-51. What is the difference between `<img>` and CSS `background-image`?

`Web Fundamentals` · Sources: Q163, Q463

I use `<img>` when the image is part of the content, because it supports `alt` and lazy loading. I use `background-image` for decoration.

**Likely follow-ups**

- Which is better for the main hero image? → `<img>`, because the browser finds it earlier, which helps LCP.

<a id="ht-52"></a>

### HT-52. Why set `width` and `height` on images?

`Web Fundamentals` · Sources: Q164, Q464

The browser can reserve the right space before the image loads, so the page does not jump. This improves the CLS score.

**Likely follow-ups**

- Does it break responsive images? → No. Add `max-width: 100%; height: auto;` and the ratio is kept.

<a id="ht-53"></a>

### HT-53. What are `srcset` and `sizes`?

`Web Fundamentals` · Sources: Q165, Q465

`srcset` lists several versions of an image and `sizes` says how wide it will appear. The browser then downloads the best fit for the screen, which saves data on phones.

**Likely follow-ups**

- Who does this in Next.js? → `next/image` creates the `srcset`; you still set `sizes` correctly.

<a id="ht-54"></a>

### HT-54. What is the `<picture>` element?

`Web Fundamentals` · Sources: Q166, Q466

It holds several `<source>` options and a fallback `<img>`. I use it to show a different crop on mobile or to offer AVIF and WebP with a JPEG fallback.

**Likely follow-ups**

- `<picture>` vs `srcset`? → `srcset` offers sizes of the same image and the browser chooses. `<picture>` lets me control which image is used.

<a id="ht-55"></a>

### HT-55. What does `loading="lazy"` do?

`Web Fundamentals` · Sources: Q167, Q467

It delays loading an image or iframe until the user scrolls near it, so the first load is faster.

**Likely follow-ups**

- When should you not use it? → On images visible at the top of the page, because it delays LCP.

<a id="ht-56"></a>

### HT-56. Compare JPEG, PNG, SVG and WebP.

`Web Fundamentals` · Sources: Q168, Q468

JPEG is for photos. PNG is lossless with transparency, good for screenshots. SVG is vector, so logos and icons stay sharp at any size. WebP is usually smaller than JPEG and PNG and supports transparency.

**Likely follow-ups**

- What about AVIF? → Often smaller than WebP, but slower to encode. Offer a fallback for old browsers.

<a id="ht-57"></a>

### HT-57. What are the types of lists in HTML?

`Web Fundamentals` · Sources: Q169, Q469

Unordered `<ul>` for bullets, ordered `<ol>` for numbered steps, and description lists `<dl>` for terms and definitions.

**Likely follow-ups**

- How do you start numbering at 5? → `<ol start="5">`.

<a id="ht-58"></a>

### HT-58. What is a description list?

`Web Fundamentals` · Sources: Q170, Q470

`<dl>` pairs a term, `<dt>`, with its description, `<dd>`. It suits glossaries and label-value details such as an order summary.

**Likely follow-ups**

- Can a term have several descriptions? → Yes, use more than one `<dd>`.

<a id="ht-59"></a>

### HT-59. How do you nest lists?

`Web Fundamentals` · Sources: Q171, Q471

Put the inner list inside an `<li>` of the outer list, not directly inside the `<ul>`.

**Likely follow-ups**

- Why? → Only `<li>` elements (and script-supporting elements) are valid direct children of a list.

<a id="ht-60"></a>

### HT-60. What are the main table tags?

`Web Fundamentals` · Sources: Q172, Q472

`<table>` for the table, `<tr>` for a row, `<th>` for a header cell and `<td>` for a data cell.

**Likely follow-ups**

- What does `<caption>` do? → It gives the table a title, which also helps screen readers.

<a id="ht-61"></a>

### HT-61. What is the difference between `<th>` and `<td>`?

`Web Fundamentals` · Sources: Q173, Q473

`<th>` is a header cell and tells screen readers what a row or column means. `<td>` is a normal data cell.

**Likely follow-ups**

- What does `scope` do? → `scope="col"` or `scope="row"` says which cells the header belongs to.

<a id="ht-62"></a>

### HT-62. What are `colspan` and `rowspan`?

`Web Fundamentals` · Sources: Q174, Q474

`colspan` makes a cell cover several columns and `rowspan` makes it cover several rows.

**Likely follow-ups**

- What is a common mistake? → Not removing the cells that are now covered, which breaks the row.

<a id="ht-63"></a>

### HT-63. What are `<thead>`, `<tbody>` and `<tfoot>`?

`Web Fundamentals` · Sources: Q175, Q475

They group the header rows, the data rows and the summary rows of a table. This helps styling, sticky headers and printing.

**Likely follow-ups**

- Can a table have several `<tbody>`? → Yes, to group rows.

<a id="ht-64"></a>

### HT-64. Why should tables not be used for page layout?

`Web Fundamentals` · Sources: Q176, Q476

Tables are for data. As layout they are rigid, hard to make responsive, and confusing for screen readers. I use Flexbox or Grid.

**Likely follow-ups**

- Is there an exception? → HTML emails, because some email clients have poor CSS support.

<a id="ht-65"></a>

### HT-65. How do you embed audio and video?

`Web Fundamentals` · Sources: Q177, Q477

With `<audio controls>` and `<video controls>`, using `<source>` children for different formats.

**Likely follow-ups**

- How do you autoplay a video? → Most browsers require `muted`: `<video autoplay muted loop playsinline>`.
- How do you add subtitles? → With `<track kind="captions">`.

<a id="ht-66"></a>

### HT-66. What is an `<iframe>`?

`Web Fundamentals` · Sources: Q178, Q478

It shows another web page inside the current one, such as a YouTube video or a map.

**Likely follow-ups**

- How do you make it safer? → Use the `sandbox` attribute and allow only what it needs.
- How do you stop others framing your site? → Send a CSP `frame-ancestors` header, which prevents clickjacking.

<a id="ht-67"></a>

### HT-67. What is the purpose of the `<form>` tag?

`Web Fundamentals` · Sources: Q179, Q479

It groups inputs, collects the user's data and sends it to a server or to a JavaScript handler. It also lets the user submit with Enter.

**Likely follow-ups**

- How do you handle it in React? → Use `onSubmit` with `event.preventDefault()`.

<a id="ht-68"></a>

### HT-68. What do the `action` and `method` attributes do?

`Web Fundamentals` · Sources: Q180, Q480

`action` is the URL that receives the data. `method` is how it is sent, `GET` or `POST`.

**Likely follow-ups**

- What are the defaults? → The current page URL and `GET`.

<a id="ht-69"></a>

### HT-69. What is the difference between `GET` and `POST` in forms?

`Web Fundamentals` · Sources: Q181, Q481

`GET` puts the data in the URL, so it can be bookmarked and is good for search, but must never carry passwords. `POST` puts it in the request body, so it is used for logins, uploads and anything that changes data.

**[CORRECTED]** The source says `POST` has no size limit. HTTP sets none, but servers do; for example Nginx allows 1 MB by default.

**Likely follow-ups**

- Is `POST` secure? → Only with HTTPS. The body is hidden from the URL but not encrypted by itself.

<a id="ht-70"></a>

### HT-70. Name the common input types in HTML5.

`Web Fundamentals` · Sources: Q182, Q482

`text`, `password`, `email`, `number`, `tel`, `url`, `date`, `checkbox`, `radio`, `file`, `range`, `color`, `search` and `hidden`.

**Likely follow-ups**

- Why use the right type? → You get basic validation and the right keyboard on mobile.
- Is `number` right for a phone number? → No, use `tel`. Phone numbers are not quantities and can start with zero.

<a id="ht-71"></a>

### HT-71. Why is `<label>` important?

`Web Fundamentals` · Sources: Q183, Q483

Screen readers announce it, so the user knows what the field is for. Clicking it also focuses the input, which gives a bigger click area.

**Likely follow-ups**

- Can a placeholder replace a label? → No. It disappears when typing and is often low contrast.

<a id="ht-72"></a>

### HT-72. How do you connect a label to an input?

`Web Fundamentals` · Sources: Q184, Q484

Match the label's `for` with the input's `id`, or wrap the input inside the label.

**Likely follow-ups**

- What about React? → Use `htmlFor`, and `useId` to create unique IDs.

<a id="ht-73"></a>

### HT-73. What is the `name` attribute used for?

`Web Fundamentals` · Sources: Q185, Q485

It is the key sent with the form data. An input without a `name` is not submitted.

**Likely follow-ups**

- How do you read it in JavaScript? → `new FormData(form).get('email')`.

<a id="ht-74"></a>

### HT-74. What is the difference between `id` and `name` in forms?

`Web Fundamentals` · Sources: Q186, Q486

`id` identifies the element on the page for labels, CSS and scripts. `name` identifies the value sent to the server.

**Likely follow-ups**

- Can two inputs share a `name`? → Yes, as radio buttons do. An `id` must be unique.

<a id="ht-75"></a>

### HT-75. What is the difference between `placeholder` and `value`?

`Web Fundamentals` · Sources: Q187, Q487

A placeholder is a hint that disappears when typing and is not submitted. `value` is the real content and is submitted.

**Likely follow-ups**

- `value` vs `defaultValue` in React? → `value` makes the input controlled; `defaultValue` only sets the starting value.

<a id="ht-76"></a>

### HT-76. How do radio buttons differ from checkboxes?

`Web Fundamentals` · Sources: Q188, Q488

Radio buttons let the user choose one option from a group. Checkboxes let the user choose any number, or switch one thing on or off.

**Likely follow-ups**

- When would you use a select instead? → When there are many options, roughly more than five.

<a id="ht-77"></a>

### HT-77. How do you group radio buttons?

`Web Fundamentals` · Sources: Q189, Q489

Give them the same `name`. The browser then allows only one to be selected.

**Likely follow-ups**

- How do you label the whole group? → Wrap it in `<fieldset>` with a `<legend>`.

<a id="ht-78"></a>

### HT-78. What are `<select>` and `<option>`?

`Web Fundamentals` · Sources: Q190, Q490

`<select>` makes a dropdown and each `<option>` is one choice in it.

**Likely follow-ups**

- How do you group options? → With `<optgroup label="...">`.

<a id="ht-79"></a>

### HT-79. When do you use `<textarea>`?

`Web Fundamentals` · Sources: Q191, Q491

For text that can have several lines, such as a comment or an address.

**Likely follow-ups**

- How do you set its value in React? → With the `value` prop, not with children.

<a id="ht-80"></a>

### HT-80. What are `<fieldset>` and `<legend>`?

`Web Fundamentals` · Sources: Q192, Q492

`<fieldset>` groups related inputs and `<legend>` gives the group a title. Screen readers read the title with the fields.

**Likely follow-ups**

- What is a handy trick? → `<fieldset disabled>` disables every control inside it, for example while submitting.

<a id="ht-81"></a>

### HT-81. What is the difference between `disabled` and `readonly`?

`Web Fundamentals` · Sources: Q193, Q493

A disabled field cannot be edited or focused, and its value is not submitted. A read-only field cannot be edited, but it can be focused and is submitted.

**Likely follow-ups**

- Does `readonly` work on a select or checkbox? → No, only on text-like inputs and textarea.

<a id="ht-82"></a>

### HT-82. What does the `required` attribute do?

`Web Fundamentals` · Sources: Q194, Q494

It stops the form from submitting until the field has a value, and the browser shows a message.

**Likely follow-ups**

- Is that enough? → No. The server must validate again, because anyone can bypass the browser.

<a id="ht-83"></a>

### HT-83. How does built-in HTML validation work?

`Web Fundamentals` · Sources: Q195, Q495

I add rules such as `required`, `type="email"`, `min`, `maxlength` or `pattern`, and the browser checks them before submitting.

**Likely follow-ups**

- How do you turn it off? → Add `novalidate` to the form, for example when you show your own messages.

<a id="ht-84"></a>

### HT-84. What is the `pattern` attribute?

`Web Fundamentals` · Sources: Q196, Q496

It checks the value against a regular expression, for example `pattern="[0-9]{6}"` for an Indian PIN code.

**Likely follow-ups**

- Does it check empty fields? → No. Add `required` as well.

<a id="ht-85"></a>

### HT-85. What are the types of `<button>`?

`Web Fundamentals` · Sources: Q197, Q497

`submit` sends the form and is the default inside a form. `button` does nothing by itself, so I add a click handler. `reset` puts the fields back to their starting values.

**Likely follow-ups**

- What is a common bug? → Forgetting `type="button"`, so a normal button submits the form.

<a id="ht-86"></a>

### HT-86. How do you upload a file using a form?

`Web Fundamentals` · Sources: Q198, Q498

Use `<input type="file">` in a form with `method="POST"` and `enctype="multipart/form-data"`.

**Likely follow-ups**

- How do you do it with `fetch`? → Send a `FormData` object and do not set `Content-Type` yourself; the browser adds the boundary.
- How do you check the file is safe? → Check size and real file type on the server, not just the extension.

<a id="sec-cs"></a>

## 8. CSS

<a id="cs-1"></a>

### CS-1. What is CSS?

`Web Fundamentals` · Sources: Q199, Q499

CSS stands for Cascading Style Sheets. It controls how HTML looks: colours, fonts, spacing and layout. Memory hook: if HTML is the skeleton, CSS is the **skin and clothes**.

**Likely follow-ups**

- What does "cascading" mean? → When several rules match, the browser follows a fixed order to choose the winner.

<a id="cs-2"></a>

### CS-2. What are inline, internal and external CSS?

`Web Fundamentals` · Sources: Q200, Q500

Inline CSS is in the `style` attribute, internal CSS is in a `<style>` tag, and external CSS is in a separate file linked with `<link>`.

**Likely follow-ups**

- Which has the highest priority? → Inline beats the others, unless a rule uses `!important`.

<a id="cs-3"></a>

### CS-3. Which of the three is preferred and why?

`Web Fundamentals` · Sources: Q201, Q501

External CSS. It keeps style apart from content, can be reused on many pages and is cached by the browser.

**Likely follow-ups**

- When is internal CSS useful? → For critical CSS that must load with the page, or for HTML emails.

<a id="cs-4"></a>

### CS-4. What is the syntax of a CSS rule?

`Web Fundamentals` · Sources: Q202, Q502

A selector, then declarations in braces: `p { color: blue; }`. `color` is the property and `blue` is the value.

**Likely follow-ups**

- What happens with an invalid value? → The browser ignores that declaration and keeps the rest.

<a id="cs-5"></a>

### CS-5. What are the types of CSS selectors?

`Web Fundamentals` · Sources: Q203, Q503

Universal `*`, element `p`, class `.btn`, ID `#nav`, attribute `[type="text"]`, pseudo-class `:hover`, pseudo-element `::before`, and combinators: space, `>`, `+` and `~`.

**Likely follow-ups**

- What does `:has()` do? → It selects an element by what it contains, such as `form:has(:invalid)`.

<a id="cs-6"></a>

### CS-6. What is the universal selector?

`Web Fundamentals` · Sources: Q205, Q505

`*` matches every element. It is mostly used for resets such as `* { box-sizing: border-box; }`.

**Likely follow-ups**

- What is its specificity? → Zero.

<a id="cs-7"></a>

### CS-7. What is a grouping selector?

`Web Fundamentals` · Sources: Q206, Q506

A comma-separated list that shares one set of styles: `h1, h2, p { margin: 0; }`.

**Likely follow-ups**

- What if one selector in the list is invalid? → The whole rule is ignored. `:is()` is more forgiving.

<a id="cs-8"></a>

### CS-8. What is the difference between descendant and child selectors?

`Web Fundamentals` · Sources: Q207, Q507

`div p` matches paragraphs at any depth inside the div. `div > p` matches only direct children.

**Likely follow-ups**

- Which is safer in components? → The child selector, because it does not affect nested content.

<a id="cs-9"></a>

### CS-9. What are sibling selectors (`+` and `~`)?

`Web Fundamentals` · Sources: Q208, Q508

`h1 + p` matches only the paragraph immediately after the heading. `h1 ~ p` matches all later sibling paragraphs.

**Likely follow-ups**

- Can CSS select a previous sibling? → Yes, with `:has()`: `p:has(+ h1)`.

<a id="cs-10"></a>

### CS-10. What are attribute selectors?

`Web Fundamentals` · Sources: Q209, Q509

They select by attribute: `input[type="email"]`, `[href^="https"]` for starts with, `[href$=".pdf"]` for ends with, and `[class*="btn"]` for contains.

**Likely follow-ups**

- What is their specificity? → The same as a class.

<a id="cs-11"></a>

### CS-11. What are pseudo-classes and pseudo-elements, and what is the difference between `:` and `::`?

`Web Fundamentals` · Sources: Q210, Q510, Q211, Q511, Q212, Q512

A pseudo-class uses one colon and selects an element in a certain state or position, such as `:hover`, `:focus` or `:first-child`. A pseudo-element uses two colons and styles a part of an element, or adds generated content, such as `::before`, `::first-line` or `::placeholder`.

**Also asked as:** What are pseudo-classes? / What are pseudo-elements? / What is the difference between : and ::?

**Likely follow-ups**

- Why does `:before` also work? → It is the old syntax, kept for compatibility.
- `:focus` vs `:focus-visible`? → `:focus-visible` applies when the browser thinks a focus ring is helpful, mainly for keyboard use.

<a id="cs-12"></a>

### CS-12. How do `::before` and `::after` work?

`Web Fundamentals` · Sources: Q213, Q513

They add a generated box as the first or last thing inside an element. They need the `content` property, even if it is an empty string.

**Likely follow-ups**

- Do they work on `<img>` or `<input>`? → Generally no, because those elements do not hold child content.
- Should you put important text in them? → No. It cannot be selected and may be missed by assistive tools.

<a id="cs-13"></a>

### CS-13. What is the difference between `:nth-child` and `:nth-of-type`?

`Web Fundamentals` · Sources: Q214, Q514

`p:nth-child(2)` matches a paragraph only if it is the second child among all siblings. `p:nth-of-type(2)` matches the second paragraph and ignores other tags.

**Likely follow-ups**

- How do you style every other row? → `tr:nth-child(even)`.

<a id="cs-14"></a>

### CS-14. What is CSS specificity and how is it calculated?

`Frontend` `Web Fundamentals` · Sources: Q045, Q099, Q215, Q515, Q216, Q516

Specificity decides which rule wins when several match the same element. I count three columns: IDs, then classes with attributes and pseudo-classes, then elements with pseudo-elements. I compare from left to right, so one ID beats any number of classes. Inline styles beat all selectors, and `!important` beats normal rules. The box model part of this question is in [CS-22](#cs-22) and [CS-24](#cs-24).

**[CORRECTED]** Your two answer files disagree. `QnA.md` uses points (1000, 100, 10, 1), which wrongly suggests that 11 classes beat an ID. The column method in `basics/qna.md` is right.

**Also asked as:** CSS specificity, and the box model (box-sizing)? / What is CSS specificity? / How is specificity calculated?

**Likely follow-ups**

- What is the specificity of `#nav .item a:hover`? → One ID, two classes (`.item` and `:hover`) and one element: (1,2,1).
- How do `:is()`, `:not()` and `:where()` count? → `:is()` and `:not()` take their most specific argument. `:where()` is always zero.

<a id="cs-15"></a>

### CS-15. What does `!important` do? Why avoid it?

`Web Fundamentals` · Sources: Q217, Q517

It makes a declaration beat all normal rules. I avoid it because the only way to override it is another `!important`, and that makes styles hard to debug.

**Likely follow-ups**

- When is it acceptable? → To override third-party inline styles, or in small utility classes.

<a id="cs-16"></a>

### CS-16. What is the cascade?

`Web Fundamentals` · Sources: Q218, Q518

It is the process that picks the final value when rules conflict. The browser checks origin and importance first, then cascade layers, then specificity, then which rule comes last.

**Likely follow-ups**

- What are cascade layers? → `@layer` groups styles in a fixed order, so a later layer beats an earlier one whatever the specificity.

<a id="cs-17"></a>

### CS-17. Which rule wins when specificity is equal?

`Web Fundamentals` · Sources: Q219, Q519

The one that comes last in the source order.

**Likely follow-ups**

- Does the order of class names in HTML matter? → No. Only the order in the CSS matters.

<a id="cs-18"></a>

### CS-18. What is inheritance in CSS?

`Web Fundamentals` · Sources: Q220, Q520

Some properties pass from a parent to its children, so setting `font-family` on `body` applies to the whole page.

**Likely follow-ups**

- Does an inherited value beat a direct rule? → No. Any rule that targets the element wins, even `*`.

<a id="cs-19"></a>

### CS-19. Which properties are inherited by default?

`Web Fundamentals` · Sources: Q221, Q521

Mostly text properties: `color`, `font-family`, `font-size`, `line-height` and `text-align`. Box properties such as margin, padding and border are not.

**Likely follow-ups**

- How do you inherit a border? → Set `border: inherit`.
- Do buttons and inputs inherit the font? → Not by default. Add `font: inherit`.

<a id="cs-20"></a>

### CS-20. What are `inherit`, `initial`, `unset` and `revert`?

`Web Fundamentals` · Sources: Q222, Q522

`inherit` takes the parent's value. `initial` uses the default from the CSS specification. `unset` acts like `inherit` for inherited properties and like `initial` for others. `revert` goes back to the browser's own style.

**Likely follow-ups**

- What is `display: initial` on a div? → `inline`, because that is the specification default. `revert` gives `block`.

<a id="cs-21"></a>

### CS-21. What is the difference between `<link>` and `@import`?

`Web Fundamentals` · Sources: Q223, Q523

`<link>` lets the browser find the stylesheet early and download files in parallel. `@import` is found only after the first CSS file loads, which adds delay. I use `<link>`.

**Likely follow-ups**

- Does `<link>` also block rendering? → Yes, but it is discovered sooner, so the wait is shorter.

<a id="cs-22"></a>

### CS-22. What is the CSS box model (content, padding, border, margin)?

`Web Fundamentals` · Sources: Q224, Q524, Q225, Q525

Every element is a box with four layers. Content is the text or image, padding is the space around it inside the border, border is the line, and margin is the space outside that separates it from other elements.

**Also asked as:** What is the CSS box model? / What are content, padding, border and margin?

**Likely follow-ups**

- Does the background cover the padding? → Yes, padding and by default the area under the border. Margin is always transparent.

<a id="cs-23"></a>

### CS-23. What is the difference between margin and padding?

`Web Fundamentals` · Sources: Q226, Q526

Padding is inside the border, takes the background colour and increases the click area. Margin is outside, is transparent and separates elements.

**Likely follow-ups**

- How do you make a small button easier to tap? → Add padding, not margin.

<a id="cs-24"></a>

### CS-24. What is `box-sizing`, and how do `content-box` and `border-box` differ?

`Web Fundamentals` · Sources: Q227, Q527, Q228, Q528

It decides what `width` and `height` include. With `content-box`, the default, padding and border are added on top. With `border-box`, they are included, so the box stays the size I set.

**Also asked as:** What is box-sizing? / What is the difference between content-box and border-box?

**Likely follow-ups**

- Give an example. → `width: 200px; padding: 20px; border: 1px solid` is 242px wide with `content-box` and 200px with `border-box`.

<a id="cs-25"></a>

### CS-25. How is an element's total width calculated?

`Web Fundamentals` · Sources: Q229, Q529

With `content-box`: width plus left and right padding plus left and right border. With `border-box`, the visible width is the width itself. Margin adds outside space in both cases.

**Likely follow-ups**

- Which JavaScript property gives the visible width? → `offsetWidth` includes padding and border.

<a id="cs-26"></a>

### CS-26. Why do developers apply `border-box` globally?

`Web Fundamentals` · Sources: Q230, Q530

It makes sizes predictable. Two columns of `width: 50%` with padding still fit in one row.

```css
*, *::before, *::after { box-sizing: border-box; }
```

**Likely follow-ups**

- Does it include margin? → No. Margins or gaps can still push the columns onto a new row.

<a id="cs-27"></a>

### CS-27. What is margin collapsing?

`Web Fundamentals` · Sources: Q231, Q531

When two vertical margins meet, they become one margin, using the larger value. For example 20px and 30px give 30px, not 50px. It can also happen between a parent and its first or last child.

**Likely follow-ups**

- Do horizontal margins collapse? → No.

<a id="cs-28"></a>

### CS-28. How do you prevent margin collapsing?

`Web Fundamentals` · Sources: Q232, Q532

Use Flexbox or Grid on the parent, add padding or a border between the margins, or set `display: flow-root` on the parent.

**Likely follow-ups**

- What do you use in practice? → `gap` in Flexbox or Grid, so margins are not involved.

<a id="cs-29"></a>

### CS-29. Can margin be negative? Can padding?

`Web Fundamentals` · Sources: Q233, Q533

Margin can, and it pulls elements closer or makes them overlap. Padding cannot; a negative value is ignored.

**Likely follow-ups**

- Where is a negative margin useful? → To make an image stretch to the edges of a padded card.

<a id="cs-30"></a>

### CS-30. How does `margin: 0 auto` center an element?

`Web Fundamentals` · Sources: Q234, Q534

`auto` shares the leftover horizontal space equally between left and right. It needs a block element with a width or `max-width`.

**Likely follow-ups**

- Why does it not center vertically? → In normal flow, vertical `auto` margins become 0. In a flex or grid container they do work.

<a id="cs-31"></a>

### CS-31. Explain margin and padding shorthand order.

`Web Fundamentals` · Sources: Q235, Q535

Four values go clockwise: top, right, bottom, left. Three values are top, left and right, bottom. Two values are vertical, then horizontal. One value is for all sides. The word **TRouBLe** helps me remember.

**Likely follow-ups**

- What is the modern option? → `margin-inline` and `margin-block`, which also work for right-to-left languages.

<a id="cs-32"></a>

### CS-32. What is the difference between `border` and `outline`?

`Web Fundamentals` · Sources: Q236, Q536

A border takes up space in the layout. An outline is drawn outside it and takes no space, so it does not move other elements. That makes it good for focus rings.

**Likely follow-ups**

- How do you add a gap to an outline? → `outline-offset`.

<a id="cs-33"></a>

### CS-33. What does `border-radius` do?

`Web Fundamentals` · Sources: Q237, Q537

It rounds the corners. `50%` on a square makes a circle.

**Likely follow-ups**

- How do you make a pill button? → Use a large value such as `999px`.

<a id="cs-34"></a>

### CS-34. How do vertical margins behave on inline elements?

`Web Fundamentals` · Sources: Q238, Q538

They have no effect on normal inline elements like `<span>`. Horizontal margins do work.

**Likely follow-ups**

- How do you fix it? → Use `display: inline-block`.

<a id="cs-35"></a>

### CS-35. What is the `overflow` property? Compare `hidden`, `scroll` and `auto`.

`Web Fundamentals` · Sources: Q239, Q539, Q240, Q540

It controls content that is bigger than its box. The default, `visible`, lets it spill out. `hidden` cuts it off, `scroll` always gives a scrollbar, and `auto` gives one only when needed.

**Also asked as:** What is the overflow property? / Compare overflow: hidden, scroll and auto.

**Likely follow-ups**

- What is a side effect of `hidden`? → It can break `position: sticky` inside and cut off dropdowns or shadows.

<a id="cs-36"></a>

### CS-36. What is the difference between `width`, `min-width` and `max-width`?

`Web Fundamentals` · Sources: Q241, Q541

`width` is the preferred size, `min-width` is the smallest allowed and `max-width` is the largest allowed.

**Likely follow-ups**

- Which wins if they conflict? → `min-width` beats `max-width`, and both beat `width`.

<a id="cs-37"></a>

### CS-37. Why can `height: 100%` fail to work?

`Web Fundamentals` · Sources: Q242, Q542

A percentage height needs a parent with a set height. If the parent's height is `auto`, there is nothing to measure against.

**Likely follow-ups**

- What do you use for a full-screen section? → `min-height: 100dvh`, which also handles mobile browser bars.

<a id="cs-38"></a>

### CS-38. How do you inspect the box model in DevTools?

`Web Fundamentals` · Sources: Q243, Q543

Right-click the element, choose Inspect and open the Computed tab. It shows a diagram of content, padding, border and margin.

**Likely follow-ups**

- How do you find why a style is not applied? → In the Styles tab, overridden rules are crossed out.

<a id="cs-39"></a>

### CS-39. What does the `display` property do?

`Web Fundamentals` · Sources: Q244, Q544

It sets how an element behaves in the layout: `block`, `inline`, `none`, or a layout for its children such as `flex` or `grid`.

**Likely follow-ups**

- Does `display: flex` affect grandchildren? → No, only direct children.

<a id="cs-40"></a>

### CS-40. Compare `block`, `inline` and `inline-block`.

`Web Fundamentals` · Sources: Q123, Q423, Q245, Q545

A block element starts on a new line and takes the full width, like `<div>` or `<p>`. An inline element stays in the text line and ignores width and height, like `<span>` or `<a>`. `inline-block` stays in the line but accepts width, height and vertical margins.

**Also asked as:** What is the difference between block and inline elements?

**Likely follow-ups**

- Is `<img>` inline? → Yes, but it is a replaced element, so width and height work on it.
- Why is there a gap below an inline image? → It sits on the text baseline. `display: block` removes the gap.

<a id="cs-41"></a>

### CS-41. Compare `display: none`, `visibility: hidden` and `opacity: 0`.

`Web Fundamentals` · Sources: Q246, Q546

`display: none` removes the element and its space. `visibility: hidden` hides it but keeps the space. `opacity: 0` is only transparent, so it keeps its space and can still be clicked and focused.

**Likely follow-ups**

- Which are hidden from screen readers? → The first two. `opacity: 0` is still read.

<a id="cs-42"></a>

### CS-42. What are the values of `position`?

`Web Fundamentals` · Sources: Q247, Q547

`static`, `relative`, `absolute`, `fixed` and `sticky`. `static` is the default.

**Likely follow-ups**

- Which ones leave the normal flow? → `absolute` and `fixed`.

<a id="cs-43"></a>

### CS-43. What is `position: static`?

`Web Fundamentals` · Sources: Q248, Q548

The default. The element stays in normal flow, and `top`, `left` and similar properties have no effect.

**Likely follow-ups**

- Does `z-index` work on it? → No, unless it is a flex or grid item.

<a id="cs-44"></a>

### CS-44. How does `position: relative` work?

`Web Fundamentals` · Sources: Q249, Q549

The element keeps its place in the flow, but I can shift it with `top` or `left` without moving others. It also becomes the reference point for absolute children.

**Likely follow-ups**

- What is its most common use? → On a parent, to hold an absolutely positioned badge or icon.

<a id="cs-45"></a>

### CS-45. How does `position: absolute` work, and what is its containing block?

`Web Fundamentals` · Sources: Q250, Q550, Q251, Q551

The element leaves the normal flow and takes no space. It is placed relative to its containing block, which is the nearest ancestor whose position is not `static`. If there is none, the page's initial containing block is used.

**Also asked as:** How does position: absolute work? / What is the containing block of an absolute element?

**Likely follow-ups**

- Can anything else become the containing block? → Yes. An ancestor with `transform` or `filter` does too.
- How do you fill the parent? → `position: absolute; inset: 0;`.

<a id="cs-46"></a>

### CS-46. What is the difference between `fixed` and `sticky`?

`Web Fundamentals` · Sources: Q252, Q552

`fixed` stays at one place on the screen and leaves the flow. `sticky` scrolls normally until it reaches a point such as `top: 0`, then sticks while its parent is in view.

**Likely follow-ups**

- When does `fixed` not follow the screen? → When an ancestor has a `transform`, because it becomes the reference.

<a id="cs-47"></a>

### CS-47. Why might `position: sticky` not work?

`Web Fundamentals` · Sources: Q253, Q553

Usually because no `top` or `bottom` value is set, an ancestor has `overflow` set to hidden, auto or scroll, or the parent is no taller than the sticky element.

**Likely follow-ups**

- What happens inside a flex row? → The item stretches to the full height, so it has no room to move. Use `align-self: flex-start`.

<a id="cs-48"></a>

### CS-48. What is `z-index`?

`Web Fundamentals` · Sources: Q254, Q554

It sets which overlapping element is in front. A higher number is closer to the viewer.

**Likely follow-ups**

- Can it be negative? → Yes. It can put an element behind its siblings.

<a id="cs-49"></a>

### CS-49. Why might `z-index` not work?

`Web Fundamentals` · Sources: Q255, Q555

Either the element is not positioned and is not a flex or grid item, or it is inside a stacking context that is itself lower than the other element.

**Likely follow-ups**

- How do you avoid this with modals? → Render them near the end of `body` with a React portal, or use `<dialog>`.

<a id="cs-50"></a>

### CS-50. What is a stacking context?

`Web Fundamentals` · Sources: Q256, Q556

A group of elements layered together as one unit. A child's `z-index` is compared only inside its group. It is created by a positioned element with a `z-index`, `opacity` below 1, `transform`, or `fixed` and `sticky` positions.

**Likely follow-ups**

- How do you create one on purpose? → `isolation: isolate`.

<a id="cs-51"></a>

### CS-51. What is `float`?

`Web Fundamentals` · Sources: Q257, Q557

It moves an element to the left or right so text wraps around it. It was once used for full layouts, but Flexbox and Grid replaced that.

**Likely follow-ups**

- When is it still useful? → To wrap text around an image in an article.

<a id="cs-52"></a>

### CS-52. What does `clear` do?

`Web Fundamentals` · Sources: Q258, Q558

It moves an element below floated elements. `clear: both` handles both sides.

**Likely follow-ups**

- What is it used for? → A footer that must sit below floated columns.

<a id="cs-53"></a>

### CS-53. What is the clearfix hack?

`Web Fundamentals` · Sources: Q259, Q559

When all children float, the parent's height collapses. The old fix is an `::after` with `content: ""`, `display: table` and `clear: both`. The modern fix is `display: flow-root` on the parent.

**Likely follow-ups**

- Why does the parent collapse? → Floated elements are out of the normal flow, so they do not count toward its height.

<a id="cs-54"></a>

### CS-54. How do you center a div horizontally and vertically?

`Web Fundamentals` · Sources: Q260, Q560

With Flexbox or Grid on the parent. The parent also needs some height.

```css
.parent { display: grid; place-items: center; min-height: 100dvh; }
/* or: display: flex; justify-content: center; align-items: center; */
```

**Likely follow-ups**

- How do you do it with `position`? → `position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);`.

<a id="cs-55"></a>

### CS-55. What is normal document flow?

`Web Fundamentals` · Sources: Q261, Q561

It is the default layout: blocks stack from top to bottom and inline content runs along the line.

**Likely follow-ups**

- What takes an element out of it? → `float`, `position: absolute` and `position: fixed`.

<a id="cs-56"></a>

### CS-56. What is the difference between `top`/`left` and `margin` for positioning?

`Web Fundamentals` · Sources: Q262, Q562

Margin changes the layout and pushes neighbours. `top` and `left` move only a positioned element and do not push others.

**Likely follow-ups**

- Which do you animate? → Neither. I use `transform`, because it does not recalculate layout.

<a id="cs-57"></a>

### CS-57. What does `object-fit` do?

`Web Fundamentals` · Sources: Q263, Q563

It controls how an image or video fills its box. `cover` fills the box and crops the extra. `contain` shows the whole image and may leave empty space.

**Likely follow-ups**

- How do you choose which part is kept? → `object-position`.

<a id="cs-58"></a>

### CS-58. What is Flexbox?

`Web Fundamentals` · Sources: Q264, Q564

A layout system for one direction at a time, a row or a column. It aligns items and shares the space between them.

**Likely follow-ups**

- Name three common uses. → Navbars, button groups and centering.

<a id="cs-59"></a>

### CS-59. What are the main axis and cross axis?

`Web Fundamentals` · Sources: Q265, Q565

The main axis is the direction the items flow. The cross axis is perpendicular to it. In a row, main is horizontal; in a column, main is vertical.

**Likely follow-ups**

- Why does this matter? → `justify-content` and `align-items` swap their visual direction when you change `flex-direction`.

<a id="cs-60"></a>

### CS-60. What is the difference between a flex container and a flex item?

`Web Fundamentals` · Sources: Q266, Q566

The container is the element with `display: flex`. The items are its direct children only.

**Likely follow-ups**

- Can an item also be a container? → Yes, nesting is common.

<a id="cs-61"></a>

### CS-61. What does `flex-direction` do?

`Web Fundamentals` · Sources: Q267, Q567

It sets the main axis: `row`, `row-reverse`, `column` or `column-reverse`. The default is `row`.

**Likely follow-ups**

- Does `row-reverse` change tab order? → No. Keyboard order still follows the HTML.

<a id="cs-62"></a>

### CS-62. Compare `justify-content` and `align-items`.

`Web Fundamentals` · Sources: Q268, Q568

`justify-content` aligns items along the main axis. `align-items` aligns them along the cross axis.

**Likely follow-ups**

- Why might `justify-content` seem to do nothing? → There is no free space, for example because an item has `flex: 1`.

<a id="cs-63"></a>

### CS-63. What is the difference between `align-items` and `align-content`?

`Web Fundamentals` · Sources: Q269, Q569

`align-items` aligns the items within each line. `align-content` spaces the lines themselves, so it matters when items wrap onto several lines.

**Likely follow-ups**

- When does `align-content` have no effect in Flexbox? → With `nowrap`, or when there is no extra height.

<a id="cs-64"></a>

### CS-64. What does `align-self` do?

`Web Fundamentals` · Sources: Q270, Q570

It overrides `align-items` for one item.

**Likely follow-ups**

- How do you push one item to the far end of a row? → `margin-left: auto`, because there is no `justify-self` in Flexbox.

<a id="cs-65"></a>

### CS-65. What does `flex-wrap` do?

`Web Fundamentals` · Sources: Q271, Q571

It lets items move to a new line when they do not fit. The default, `nowrap`, keeps them on one line and shrinks them.

**Likely follow-ups**

- Flex wrap or Grid for cards? → Grid if the columns must line up on every row.

<a id="cs-66"></a>

### CS-66. Explain `flex-grow`.

`Web Fundamentals` · Sources: Q272, Q572

It sets how much of the free space an item takes. `0` means it does not grow. If all items have `1`, they share the space equally.

**Likely follow-ups**

- Does `flex-grow: 2` make an item twice as wide? → Not always. It takes twice the share of the leftover space, not of the total width.

<a id="cs-67"></a>

### CS-67. Explain `flex-shrink`.

`Web Fundamentals` · Sources: Q273, Q573

It sets how much an item shrinks when there is not enough space. The default is `1`, and `0` stops it from shrinking.

**Likely follow-ups**

- Why does long text overflow a flex item? → Items have `min-width: auto`. Set `min-width: 0`.

<a id="cs-68"></a>

### CS-68. What is `flex-basis`? How does it differ from `width`?

`Web Fundamentals` · Sources: Q274, Q574

It is the item's starting size along the main axis, before growing or shrinking. In a column it controls height, while `width` is always horizontal.

**Likely follow-ups**

- Which wins if both are set? → `flex-basis`, unless it is `auto`; then `width` is used.

<a id="cs-69"></a>

### CS-69. What does `flex: 1` mean?

`Web Fundamentals` · Sources: Q275, Q575

It is short for grow 1, shrink 1, basis 0%. Items with it share the container equally.

**Likely follow-ups**

- `flex: 1` vs `flex: auto`? → `auto` starts from the content size, so longer content gets a wider item.

<a id="cs-70"></a>

### CS-70. What is the `gap` property?

`Web Fundamentals` · Sources: Q276, Q576

It adds space between flex or grid items, but not on the outer edges.

**Likely follow-ups**

- Why is it better than margin? → You do not have to remove the margin from the last item.

<a id="cs-71"></a>

### CS-71. What does the `order` property do?

`Web Fundamentals` · Sources: Q277, Q577

It changes the visual order of items without changing the HTML.

**Likely follow-ups**

- What is the risk? → Keyboard and screen reader order still follow the HTML, so the page can feel confusing.

<a id="cs-72"></a>

### CS-72. How do you build a navbar using Flexbox?

`Web Fundamentals` · Sources: Q278, Q578

I make the nav a flex container, push the logo and links apart with `space-between`, and center them vertically with `align-items`.

```css
nav { display: flex; justify-content: space-between; align-items: center; gap: 1rem; }
```

**Likely follow-ups**

- How do you make it responsive? → Wrap the links or hide them behind a menu button on small screens, using `aria-expanded` on the button.

<a id="cs-73"></a>

### CS-73. What is CSS Grid?

`Web Fundamentals` · Sources: Q279, Q579

A layout system for rows and columns at the same time. I set it with `display: grid` on the parent.

**Likely follow-ups**

- What is subgrid? → It lets a nested grid use the parent's tracks, so content lines up across cards.

<a id="cs-74"></a>

### CS-74. Flexbox vs Grid: when do you use which?

`Frontend` `Web Fundamentals` · Sources: Q044, Q098, Q280, Q580

Flexbox is for one direction, such as a navbar or a row of buttons, where the content decides the size. Grid is for rows and columns together, such as a page layout or a dashboard. I often use both: Grid for the page and Flexbox inside each card.

**Also asked as:** Flexbox vs Grid: when to use which? / When do you use Grid instead of Flexbox?

**Likely follow-ups**

- Can Grid do everything Flexbox does? → Much of it, but Flexbox is simpler for content of unknown size in one line.

<a id="cs-75"></a>

### CS-75. What are grid tracks, lines, cells and areas?

`Web Fundamentals` · Sources: Q281, Q581

Lines are the numbered dividers. A track is a full row or column between two lines. A cell is where one row meets one column. An area is a rectangle of cells.

**Likely follow-ups**

- What does line `-1` mean? → The last line, so `grid-column: 1 / -1` spans the full width.

<a id="cs-76"></a>

### CS-76. What do `grid-template-columns` and `rows` do?

`Web Fundamentals` · Sources: Q282, Q582

They set how many columns or rows there are and how big each one is, such as `200px 1fr 1fr`.

**Likely follow-ups**

- What if there are more items than rows? → Grid creates extra rows; `grid-auto-rows` sets their size.

<a id="cs-77"></a>

### CS-77. What is the `fr` unit?

`Web Fundamentals` · Sources: Q283, Q583

It is a share of the free space left in the grid after fixed sizes and gaps.

**Likely follow-ups**

- Why can `1fr` overflow? → It will not go below its content's minimum size. Use `minmax(0, 1fr)`.

<a id="cs-78"></a>

### CS-78. What does `repeat()` do?

`Web Fundamentals` · Sources: Q284, Q584

It avoids repetition: `repeat(3, 1fr)` is the same as `1fr 1fr 1fr`.

**Likely follow-ups**

- Can the count be automatic? → Yes, with `auto-fit` or `auto-fill`.

<a id="cs-79"></a>

### CS-79. What does `minmax()` do?

`Web Fundamentals` · Sources: Q285, Q585

It sets a minimum and maximum size for a track. `minmax(250px, 1fr)` is at least 250px and grows to share the space.

**Likely follow-ups**

- How do you stop overflow on very small screens? → `minmax(min(250px, 100%), 1fr)`.

<a id="cs-80"></a>

### CS-80. Compare `auto-fit` and `auto-fill`.

`Web Fundamentals` · Sources: Q286, Q586

Both create as many columns as fit. `auto-fit` collapses empty columns, so the items stretch. `auto-fill` keeps the empty columns.

```css
.cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 1rem; }
```

**Likely follow-ups**

- When do you see the difference? → Only when there are too few items to fill one row.

<a id="cs-81"></a>

### CS-81. What is `grid-template-areas`?

`Web Fundamentals` · Sources: Q287, Q587

It lets me name areas and draw the layout as text, for example `"header header" "sidebar main"`. Each child gets its place with `grid-area`.

**Likely follow-ups**

- How do you leave a cell empty? → Use a dot.
- Why is it good for responsive design? → One media query can redraw the whole layout.

<a id="cs-82"></a>

### CS-82. How do you make an item span multiple columns?

`Web Fundamentals` · Sources: Q288, Q588

Use `grid-column: span 2`, or give the start and end lines, such as `grid-column: 1 / 3`.

**Likely follow-ups**

- How many columns does `1 / 3` cover? → Two, from line 1 to line 3.

<a id="cs-83"></a>

### CS-83. What is responsive web design, and how do you make a layout responsive?

`Frontend` `Web Fundamentals` · Sources: Q046, Q100, Q289, Q589

Responsive design means one page that adapts to any screen size. I write mobile styles first and add `min-width` media queries for larger screens. I use Flexbox and Grid instead of fixed widths, relative units such as `rem` and `%`, `clamp()` for text, and images with `max-width: 100%`. The viewport meta tag is required.

**Also asked as:** How do you make a layout responsive? / What is responsive web design?

**Likely follow-ups**

- How do you test it? → Resize in DevTools, then check real phones, including landscape and 200% zoom.

<a id="cs-84"></a>

### CS-84. What are media queries?

`Web Fundamentals` · Sources: Q290, Q590

CSS rules that apply only when a condition is true, such as screen width: `@media (min-width: 768px) { ... }`.

**Likely follow-ups**

- Can they check more than width? → Yes: `prefers-color-scheme`, `prefers-reduced-motion`, `hover` and `print`.

<a id="cs-85"></a>

### CS-85. What is mobile-first design?

`Web Fundamentals` · Sources: Q291, Q591

I write the base CSS for small screens and add rules for larger ones with `min-width`. Phones get simpler CSS, and I focus on the most important content first.

**Likely follow-ups**

- Which framework works this way? → Tailwind. A plain class is for all sizes, and `md:` applies from that size up.

<a id="cs-86"></a>

### CS-86. What are breakpoints?

`Web Fundamentals` · Sources: Q292, Q592

The widths where the layout changes, commonly 640, 768, 1024 and 1280px.

**Likely follow-ups**

- How do you choose them? → Where the design starts to look wrong, not for specific devices.

<a id="cs-87"></a>

### CS-87. What is the difference between responsive and adaptive design?

`Web Fundamentals` · Sources: Q293, Q593

Responsive design is one fluid layout that fits every width. Adaptive design uses a few fixed layouts for chosen widths.

**Likely follow-ups**

- Which is more common today? → Responsive, because there are too many screen sizes to target one by one.

<a id="cs-88"></a>

### CS-88. Compare `px`, `em` and `rem`.

`Web Fundamentals` · Sources: Q294, Q594

`px` is fixed. `em` is relative to the element's own font size, or to the parent's when used for `font-size`, so it can compound when nested. `rem` is relative to the root font size, usually 16px. I use `rem` for text and spacing, because it respects the user's browser font setting.

**Likely follow-ups**

- When is `em` better? → For padding that should scale with the button's own text.

<a id="cs-89"></a>

### CS-89. What is the difference between `%` and `vw`/`vh`?

`Web Fundamentals` · Sources: Q295, Q595

`%` is relative to the parent. `vw` and `vh` are relative to the browser window.

**Likely follow-ups**

- Why does `100vw` cause a horizontal scrollbar? → On many desktops it includes the scrollbar's width. Use `width: 100%`.
- Why use `dvh`? → It changes as mobile browser bars show and hide.

<a id="cs-90"></a>

### CS-90. Which units are absolute and which are relative?

`Web Fundamentals` · Sources: Q296, Q596

Absolute: `px`, `pt`, `cm` and `in`. Relative: `rem`, `em`, `%`, `vw`, `vh`, `dvh` and `ch`.

**Likely follow-ups**

- What is `ch` good for? → Line length, for example `max-width: 65ch`.

<a id="cs-91"></a>

### CS-91. How do you make images responsive?

`Web Fundamentals` · Sources: Q297, Q597

With `max-width: 100%; height: auto;`, so an image shrinks with its container and keeps its shape. I add `srcset` so phones download smaller files.

**Likely follow-ups**

- Why `max-width` and not `width`? → `width: 100%` can stretch a small image and make it blurry.

<a id="cs-92"></a>

### CS-92. What does `calc()` do?

`Web Fundamentals` · Sources: Q298, Q598

It does maths with mixed units, such as `width: calc(100% - 40px)`.

**Likely follow-ups**

- What syntax mistake is common? → Missing spaces around `+` or `-`, which makes the value invalid.

<a id="cs-93"></a>

### CS-93. What does `clamp()` do?

`Web Fundamentals` · Sources: Q299, Q599

It sets a minimum, a flexible preferred value and a maximum: `clamp(1rem, 2.5vw, 2rem)`.

**Likely follow-ups**

- How would you write it without `clamp`? → `max(1rem, min(2.5vw, 2rem))`.

<a id="cs-94"></a>

### CS-94. Compare `min-width` and `max-width` media queries.

`Web Fundamentals` · Sources: Q300, Q600

`min-width: 768px` applies from 768px up, which suits mobile-first. `max-width: 767px` applies up to 767px, which suits desktop-first.

**Likely follow-ups**

- Is there a newer syntax? → Yes: `@media (width >= 768px)`.

<a id="cs-95"></a>

### CS-95. What are container queries?

`Web Fundamentals` · Sources: Q301, Q601

They style a component by the size of its container instead of the screen, so one card can adapt in a sidebar and in a wide column. The container needs `container-type: inline-size`.

**Likely follow-ups**

- When do you still use media queries? → For the overall page layout and user preferences.

<a id="cs-96"></a>

### CS-96. How do you make a table responsive?

`Web Fundamentals` · Sources: Q302, Q602

I wrap it in a container with `overflow-x: auto`, so only the table scrolls. For simple data I can show each row as a card on mobile.

**Likely follow-ups**

- What does the scroll container need for accessibility? → `tabindex="0"` and a label, so keyboard users can scroll it.

<a id="cs-97"></a>

### CS-97. What is fluid typography?

`Web Fundamentals` · Sources: Q303, Q603

Text that scales smoothly with the screen width, usually with `clamp()`, instead of jumping at breakpoints.

**Likely follow-ups**

- Why mix `rem` with `vw`? → Text sized only in `vw` does not grow properly when the user zooms.

<a id="cs-98"></a>

### CS-98. What are the ways to define colors in CSS?

`Web Fundamentals` · Sources: Q304, Q604

Names, hex like `#ff0000`, `rgb()`, `hsl()`, and the newer `oklch()`, all with optional transparency.

**Likely follow-ups**

- Why use HSL or OKLCH? → It is easy to make lighter or darker shades by changing one number.

<a id="cs-99"></a>

### CS-99. Compare `opacity` and `rgba()`.

`Web Fundamentals` · Sources: Q305, Q605

`opacity` fades the whole element with its children. `rgba()` makes only one colour transparent, so the text stays solid.

**Likely follow-ups**

- Can a child undo the parent's opacity? → No.

<a id="cs-100"></a>

### CS-100. What are CSS variables?

`Web Fundamentals` · Sources: Q306, Q606

Reusable values, defined as `--primary: #3b82f6` and used with `var(--primary)`. They follow the cascade and can change while the page is running, so they are good for dark mode.

**Likely follow-ups**

- How do you set a fallback? → `var(--primary, blue)`.
- How do you change one from JavaScript? → `document.documentElement.style.setProperty('--primary', 'red')`.

<a id="cs-101"></a>

### CS-101. What is the difference between CSS variables and Sass variables?

`Web Fundamentals` · Sources: Q307, Q607

CSS variables exist in the browser and can change at runtime. Sass variables are replaced with fixed values at build time.

**Likely follow-ups**

- Can a CSS variable be used in a media query condition? → No. A Sass variable can.

<a id="cs-102"></a>

### CS-102. What is a CSS preprocessor?

`Web Fundamentals` · Sources: Q308, Q608

A tool such as Sass that adds features like mixins, loops and nesting, then compiles to normal CSS.

**Likely follow-ups**

- Do you still need one? → Less often, because CSS now has variables and nesting.

<a id="cs-103"></a>

### CS-103. What are CSS transitions?

`Web Fundamentals` · Sources: Q309, Q609

They animate a change from one value to another over time, such as a colour change on hover: `transition: background-color 0.2s ease`.

**Likely follow-ups**

- Why can `display: none` not simply fade out? → `display` switches at once, so you animate `opacity` too. Newer browsers can delay the switch with `transition-behavior: allow-discrete`.

<a id="cs-104"></a>

### CS-104. How do animations differ from transitions?

`Web Fundamentals` · Sources: Q310, Q610

A transition needs a trigger and goes from one state to another. An animation uses keyframes, can start by itself, have many steps and repeat.

**[CORRECTED]** The source says animations "loop infinitely". They run once by default and loop only if you set `animation-iteration-count: infinite`.

**Likely follow-ups**

- How do you respect users who dislike motion? → Reduce it inside `@media (prefers-reduced-motion: reduce)`.

<a id="cs-105"></a>

### CS-105. What are `@keyframes`?

`Web Fundamentals` · Sources: Q311, Q611

They define the steps of an animation, from `0%` to `100%` or `from` and `to`. The `animation` property then attaches them to an element.

**Likely follow-ups**

- How do you keep the final state? → `animation-fill-mode: forwards`.

<a id="cs-106"></a>

### CS-106. What does the `transform` property do?

`Web Fundamentals` · Sources: Q312, Q612

It moves, rotates, scales or skews an element without affecting the layout around it. The browser can usually handle it on the GPU, so it animates smoothly.

**Likely follow-ups**

- Which properties are best to animate? → `transform` and `opacity`.

<a id="cs-107"></a>

### CS-107. What are CSS sprites?

`Web Fundamentals` · Sources: Q313, Q613

Many small icons combined in one image, with `background-position` showing the right part. This reduced the number of requests.

**Likely follow-ups**

- Why are they rare now? → SVG icons are sharper, and HTTP/2 handles many small files well.

<a id="cs-108"></a>

### CS-108. What are web fonts and `@font-face`?

`Web Fundamentals` · Sources: Q314, Q614

Web fonts are downloaded by the page instead of installed on the device. `@font-face` gives the font a name and file location, usually a `.woff2` file.

**Likely follow-ups**

- What does `font-display: swap` do? → It shows fallback text at once and swaps in the font when it loads.
- What does Next.js offer? → `next/font` hosts fonts with your site and reduces layout shift.

<a id="cs-109"></a>

### CS-109. What is a font fallback stack?

`Web Fundamentals` · Sources: Q315, Q615

A list of fonts in order, such as `'Inter', Arial, sans-serif`. If the first is missing or still loading, the next is used.

**Likely follow-ups**

- Why end with `sans-serif`? → It is a generic family that every device has.

<a id="cs-110"></a>

### CS-110. What is a CSS reset? How does `normalize.css` differ?

`Web Fundamentals` · Sources: Q316, Q616

A reset removes the browser's default styles. Normalize keeps useful defaults but makes them consistent across browsers.

**Likely follow-ups**

- What does Tailwind use? → Its own reset, called Preflight.

<a id="cs-111"></a>

### CS-111. What is BEM naming?

`Web Fundamentals` · Sources: Q317, Q617

Block, Element, Modifier: `.card__title--active`. It keeps selectors flat and makes class names easy to understand.

**Likely follow-ups**

- What are the alternatives? → CSS Modules or utility classes, which avoid name clashes in other ways.

<a id="cs-112"></a>

### CS-112. Compare Bootstrap and Tailwind CSS.

`Web Fundamentals` · Sources: Q318, Q618

Bootstrap gives ready-made components, so it is quick to start but sites can look alike. Tailwind gives small utility classes, so I build my own design, and unused CSS is removed in the build.

**Likely follow-ups**

- What is the downside of Tailwind? → Long class lists. Extract repeated ones into React components.

<a id="cs-113"></a>

### CS-113. How do you translate a Figma design into pixel-accurate, responsive code?

`Frontend` · Sources: Q037, Q091

First I read the design tokens: colours, fonts, spacing and radius, and put them in CSS variables or the Tailwind config. Then I map Auto Layout to Flexbox or Grid and avoid fixed sizes. I build mobile-first, check long text and image ratios, and add the states that designs often miss: hover, focus, disabled, loading, empty and error. Finally I compare my page with the design side by side.

**Likely follow-ups**

- What if the design has no mobile version? → I ask the designer, or propose a layout and confirm it before building.

<a id="sec-wb"></a>

## 9. Browser and Web Basics

<a id="wb-1"></a>

### WB-1. What happens when you type a URL and press Enter?

`Web Fundamentals` · Sources: Q319, Q619

The browser checks its caches, then uses DNS to turn the domain into an IP address. It opens a TCP connection and a TLS handshake for HTTPS, then sends an HTTP request. The server returns HTML. The browser parses it, downloads CSS, JavaScript and images, and renders the page.

**Likely follow-ups**

- Where can caching happen? → In the browser, the operating system's DNS cache, the CDN and the server.
- What is different with HTTP/3? → It runs over QUIC on UDP, so setup is faster.

<a id="wb-2"></a>

### WB-2. How does a browser render a page?

`Web Fundamentals` · Sources: Q320, Q620

HTML becomes the DOM and CSS becomes the CSSOM. Together they form the render tree. Then the browser calculates sizes and positions, which is layout, draws the pixels, which is paint, and combines the layers, which is compositing.

**Likely follow-ups**

- What blocks rendering? → CSS blocks rendering. A normal script blocks HTML parsing, so use `defer`.

<a id="wb-3"></a>

### WB-3. What is the DOM?

`Web Fundamentals` · Sources: Q321, Q621

The Document Object Model is a live tree of the page that JavaScript can read and change.

**Likely follow-ups**

- DOM vs HTML source? → The source is the text from the server. The DOM is the current state after parsing and scripts.

<a id="wb-4"></a>

### WB-4. What is the CSSOM?

`Web Fundamentals` · Sources: Q322, Q622

The CSS Object Model is the browser's tree of all CSS rules. It is combined with the DOM to decide the final style of each element.

**Likely follow-ups**

- Why can CSS delay JavaScript? → A script may ask for styles, so it waits for earlier stylesheets to load.

<a id="wb-5"></a>

### WB-5. What is the render tree?

`Web Fundamentals` · Sources: Q323, Q623

The DOM and CSSOM combined, containing only what will be displayed. `<head>` and `display: none` elements are left out.

**Likely follow-ups**

- Is `visibility: hidden` included? → Yes, because it still takes space.

<a id="wb-6"></a>

### WB-6. What is the difference between reflow and repaint?

`Web Fundamentals` · Sources: Q324, Q624

Reflow recalculates sizes and positions, for example after a width change. Repaint only redraws, for example after a colour change. Reflow costs more because it can affect many elements and usually leads to a repaint too.

**Likely follow-ups**

- What is layout thrashing? → Reading a size and writing a style again and again in a loop, which forces repeated reflows. Do all reads first, then all writes.

<a id="wb-7"></a>

### WB-7. What is the difference between a website and a web application?

`Web Fundamentals` · Sources: Q325, Q625

A website mainly shows information, like a blog. A web application lets users do things and keeps state, like Gmail or a food delivery app.

**Likely follow-ups**

- What is a PWA? → A web app that can be installed and can work offline through a service worker.

<a id="wb-8"></a>

### WB-8. What is the difference between static and dynamic websites?

`Web Fundamentals` · Sources: Q326, Q626

A static site sends the same ready-made files to everyone, so it is fast and cheap. A dynamic site creates content per user or request, usually from a database.

**Likely follow-ups**

- Where does Next.js fit? → It can do both, page by page.

<a id="wb-9"></a>

### WB-9. What are client and server?

`Web Fundamentals` · Sources: Q327, Q627

The client asks for something, such as a browser or a mobile app. The server receives the request, runs logic and sends a response.

**Likely follow-ups**

- Can a server be a client? → Yes, when it calls another service such as a payment API.

<a id="wb-10"></a>

### WB-10. What is DNS?

`Web Fundamentals` · Sources: Q328, Q628

The Domain Name System turns a name like `google.com` into an IP address, like a phone book for the internet.

**Likely follow-ups**

- A record vs CNAME? → An A record points to an IPv4 address. A CNAME points to another name.

<a id="wb-11"></a>

### WB-11. What are a domain name and web hosting?

`Web Fundamentals` · Sources: Q329, Q629

The domain is the site's address. Hosting is the server space where the site's files or app run.

**Likely follow-ups**

- How are they connected? → DNS records point the domain to the host.

<a id="wb-12"></a>

### WB-12. What are cookies?

`Web Fundamentals` · Sources: Q330, Q630

Small pieces of data, about 4KB each, stored by the browser and sent automatically with matching requests. They are used for login sessions and preferences.

**Likely follow-ups**

- What do `HttpOnly`, `Secure` and `SameSite` do? → `HttpOnly` hides the cookie from JavaScript, `Secure` sends it only over HTTPS, and `SameSite` limits cross-site sending.

<a id="wb-13"></a>

### WB-13. `localStorage` vs `sessionStorage` vs cookies?

`Frontend` `Web Fundamentals` · Sources: Q048, Q102, Q331, Q631

Cookies are small, about 4KB, and are sent to the server automatically, so they suit login sessions with `HttpOnly` and `Secure`. `localStorage` holds about 5MB and stays until cleared, so it suits things like a theme. `sessionStorage` is similar but is cleared when the tab closes. Both storages stay in the browser.

**[CORRECTED]** The source says cookies go with "every HTTP request". They go only with requests that match their domain, path and `SameSite` rules.

**Also asked as:** Compare cookies, localStorage and sessionStorage.

**Likely follow-ups**

- Where would you store a JWT? → I prefer an `HttpOnly` cookie, because an XSS attack can read `localStorage`. With cookies I also need CSRF protection.
- Does `sessionStorage` survive a refresh? → Yes. It is cleared when the tab closes.

<a id="wb-14"></a>

### WB-14. What is browser caching?

`Web Fundamentals` · Sources: Q332, Q632

The browser keeps files such as CSS, JavaScript and images so repeat visits are faster. The server controls it with the `Cache-Control` header.

**Likely follow-ups**

- How do you update a cached file? → Put a content hash in the file name, cache it for a long time, and keep the HTML on a short cache.
- What is an ETag? → A version label. If it has not changed, the server replies `304` without the body.

<a id="wb-15"></a>

### WB-15. What are vendor prefixes?

`Web Fundamentals` · Sources: Q333, Q633

Prefixes like `-webkit-` that browsers used for new CSS features before they were standard. Autoprefixer adds the needed ones.

**Likely follow-ups**

- Do you write them by hand? → Rarely. One you may still see is `-webkit-line-clamp`.

<a id="wb-16"></a>

### WB-16. What is cross-browser compatibility, and how do you ensure it across browsers and devices?

`Frontend` `Web Fundamentals` · Sources: Q043, Q097, Q352, Q652

It means the site works well in different browsers and on different devices. I use standard features, set the supported browsers in Browserslist, and let Autoprefixer and Babel or SWC handle older ones. I check support on caniuse, use `@supports` for fallbacks, and test on real browsers, especially Safari on iPhone, where `100vh` is a known problem and `100dvh` helps.

**Also asked as:** How do you ensure cross-browser and cross-device compatibility? / What is cross-browser compatibility?

**Likely follow-ups**

- Does Babel add missing features such as `fetch`? → No. It converts syntax. Missing APIs need a polyfill.

<a id="sec-ap"></a>

## 10. Accessibility, SEO and Performance

<a id="ap-1"></a>

### AP-1. What is web accessibility?

`Web Fundamentals` · Sources: Q334, Q634

Building sites that everyone can use, including people with visual, hearing, movement or cognitive disabilities.

**Likely follow-ups**

- How do you check it? → Run Lighthouse or axe, then test with only the keyboard and with a screen reader. Automatic tools find only part of the problems.

<a id="ap-2"></a>

### AP-2. What is WCAG?

`Web Fundamentals` · Sources: Q335, Q635

The Web Content Accessibility Guidelines are the main standard. The four principles are Perceivable, Operable, Understandable and Robust (**POUR**). The levels are A, AA and AAA, and AA is the usual target.

**Likely follow-ups**

- Give one AA rule. → Normal text needs a contrast ratio of at least 4.5:1.

<a id="ap-3"></a>

### AP-3. What are ARIA attributes?

`Web Fundamentals` · Sources: Q336, Q636

ARIA stands for Accessible Rich Internet Applications. Its attributes tell screen readers the role, name or state of custom elements, such as `aria-label`, `aria-expanded` and `role="dialog"`.

**Likely follow-ups**

- What does `aria-live` do? → It announces content that changes, such as an order status update.

<a id="ap-4"></a>

### AP-4. Why prefer native HTML over ARIA?

`Web Fundamentals` · Sources: Q337, Q637

Native elements already have the right behaviour. A `<button>` has focus, keyboard support and a role. ARIA only changes what is announced, so with a `<div>` I would have to write the behaviour myself.

**Likely follow-ups**

- What is the first rule of ARIA? → Do not use it if a native element does the job. "No ARIA is better than bad ARIA."

<a id="ap-5"></a>

### AP-5. How do you make a site keyboard accessible?

`Web Fundamentals` · Sources: Q338, Q638

Use real buttons, links and inputs, keep a logical tab order and a visible focus style, and let Escape close menus and dialogs.

**Likely follow-ups**

- What should happen to focus in a modal? → It moves inside, stays inside while open, and returns to the opening button when closed.

<a id="ap-6"></a>

### AP-6. What does `tabindex` do?

`Web Fundamentals` · Sources: Q339, Q639

It controls keyboard focus. `0` adds the element to the normal tab order. `-1` allows focus only from JavaScript. Positive values should be avoided because they break the natural order.

**Likely follow-ups**

- When do you use `-1`? → To move focus to an error message or a dialog title.

<a id="ap-7"></a>

### AP-7. Why should focus outlines not be removed?

`Web Fundamentals` · Sources: Q340, Q640

Keyboard users would not know where they are on the page. If the default looks wrong, I style `:focus-visible` instead.

**Likely follow-ups**

- Why `:focus-visible`? → It usually hides the ring for mouse clicks but shows it for keyboard use.

<a id="ap-8"></a>

### AP-8. What is a screen reader?

`Web Fundamentals` · Sources: Q341, Q641

Software that reads the page aloud or sends it to a braille display, such as NVDA, JAWS or VoiceOver.

**Likely follow-ups**

- How do its users move around? → By headings, landmarks, links and form fields, which is why semantic HTML matters.

<a id="ap-9"></a>

### AP-9. Why is color contrast important?

`Web Fundamentals` · Sources: Q342, Q642

Low contrast is hard to read for people with low vision and for anyone in bright light. WCAG AA asks for 4.5:1 for normal text and 3:1 for large text.

**Likely follow-ups**

- Is colour alone enough to show an error? → No. Add text or an icon for colour-blind users.

<a id="ap-10"></a>

### AP-10. What is SEO?

`Web Fundamentals` · Sources: Q343, Q643

Search Engine Optimization means improving a site's content, structure and speed so that it ranks better in search results.

**Likely follow-ups**

- Why is a client-only React app harder for SEO? → The first HTML is almost empty, so crawlers must run JavaScript. Server rendering solves this.

<a id="ap-11"></a>

### AP-11. Which HTML tags matter for SEO?

`Web Fundamentals` · Sources: Q344, Q644

The title, meta description, headings, semantic tags, links with clear text and image `alt` text.

**Likely follow-ups**

- What is a canonical tag? → `<link rel="canonical">` names the main URL when several pages have similar content.

<a id="ap-12"></a>

### AP-12. What is the meta description?

`Web Fundamentals` · Sources: Q345, Q645

A short summary of the page that search engines may show under the title.

**Likely follow-ups**

- Does it improve ranking? → Not directly, but a good one gets more clicks. Google may also show different text.

<a id="ap-13"></a>

### AP-13. What are Open Graph tags?

`Web Fundamentals` · Sources: Q346, Q646

Meta tags such as `og:title` and `og:image` that control the preview card when a link is shared on WhatsApp or LinkedIn.

**Likely follow-ups**

- How do you set them in Next.js? → With the `metadata` export or `generateMetadata`.

<a id="ap-14"></a>

### AP-14. What are `robots.txt` and `sitemap.xml`?

`Web Fundamentals` · Sources: Q347, Q647

`robots.txt` tells crawlers which paths they may crawl. `sitemap.xml` lists the important pages so they are found faster.

**Likely follow-ups**

- Does `robots.txt` keep a page out of Google? → Not reliably. Use a `noindex` tag, or a login for private pages. It is not a security control.

<a id="ap-15"></a>

### AP-15. How do you improve page load speed?

`Web Fundamentals` · Sources: Q348, Q648

First I measure with Lighthouse. Then I optimise images, split and minify JavaScript, use Brotli compression, serve files from a CDN and set good cache headers. I also check slow server responses.

**Likely follow-ups**

- Which one first? → The biggest cost in the report, which is often images or JavaScript.
- Lab data vs field data? → Lighthouse is a lab test. Field data comes from real users and is what matters most.

<a id="ap-16"></a>

### AP-16. What is minification?

`Web Fundamentals` · Sources: Q349, Q649

Removing spaces and comments and shortening names in code files so they download faster. Build tools do it automatically.

**Likely follow-ups**

- Minification vs compression? → Minification changes the code. Gzip or Brotli compress it for transfer. Use both.

<a id="ap-17"></a>

### AP-17. What is a CDN?

`Web Fundamentals` · Sources: Q350, Q650

A Content Delivery Network keeps copies of files on servers around the world, so each user downloads from a nearby one.

**Likely follow-ups**

- Can it do more than files? → Yes: cache HTML, absorb traffic spikes and help block attacks.

<a id="ap-18"></a>

### AP-18. What are Core Web Vitals (LCP, INP, CLS)?

`Frontend` `Web Fundamentals` · Sources: Q041, Q095, Q351, Q651

They are Google's three user experience metrics. LCP (Largest Contentful Paint) is how fast the largest content appears, and good is 2.5 seconds or less. INP (Interaction to Next Paint) is how quickly the page reacts to clicks and key presses, and good is 200 milliseconds or less. CLS (Cumulative Layout Shift) is how much the layout jumps, and good is 0.1 or less.

**Also asked as:** What are Core Web Vitals?

**Likely follow-ups**

- How do you improve each? → LCP: optimise and prioritise the hero image and server response. INP: break up long JavaScript tasks. CLS: set image sizes and reserve space.
- Which metric did INP replace? → FID, in March 2024.

<a id="ap-19"></a>

### AP-19. How do you optimize images and bundle size?

`Frontend` · Sources: Q042, Q096

For images, I use WebP or AVIF, the right size through `srcset`, set width and height, and lazy load the ones below the fold. The main hero image gets `fetchpriority="high"`. For the bundle, I check it with an analyzer such as `webpack-bundle-analyzer`, split code by route, replace heavy libraries (for example `moment` with `date-fns`), and import only what I need so tree-shaking works.

**Likely follow-ups**

- What is tree-shaking? → The build tool removes exports that are never used. It needs ES modules.
- What does `next/image` do for you? → Resizing, modern formats, lazy loading and reserved space.

<a id="ap-20"></a>

### AP-20. What is the difference between progressive enhancement and graceful degradation?

`Web Fundamentals` · Sources: Q353, Q653

Progressive enhancement starts with a basic version that works everywhere and adds features for better browsers. Graceful degradation starts with the full version and adds fallbacks for older ones.

**Likely follow-ups**

- Give an example. → A form that submits normally without JavaScript and becomes instant with it.

<a id="sec-be"></a>

## 11. Backend and HTTP

<a id="be-1"></a>

### BE-1. What is backend development?

`Web Fundamentals` · Sources: Q354, Q654

Building the server side: business logic, databases, authentication and the APIs that the frontend uses.

**Likely follow-ups**

- What does your backend stack do? → Say it from your own work, for example NestJS for the API, PostgreSQL or MongoDB for data, and Redis for cache and queues.

<a id="be-2"></a>

### BE-2. What is the difference between frontend and backend?

`Web Fundamentals` · Sources: Q355, Q655

The frontend runs in the user's browser and shows the interface. The backend runs on the server and handles data, security and business rules.

**Likely follow-ups**

- Where should validation happen? → Both. The frontend for a quick response, the backend for safety.

<a id="be-3"></a>

### BE-3. What is a web server?

`Web Fundamentals` · Sources: Q356, Q656

Software that listens for HTTP requests and sends back files or data, such as Nginx, Apache or a Node.js app.

**Likely follow-ups**

- Why put Nginx in front of Node.js? → For HTTPS, static files, compression and load balancing.

<a id="be-4"></a>

### BE-4. What is an API?

`Web Fundamentals` · Sources: Q357, Q657

An Application Programming Interface is an agreed way for two programs to talk. For example, the frontend calls `GET /orders` and gets JSON back.

**Likely follow-ups**

- REST vs GraphQL? → REST has many URLs with fixed responses. GraphQL has one endpoint, and the client asks for the fields it needs.

<a id="be-5"></a>

### BE-5. What is a REST API?

`Web Fundamentals` · Sources: Q358, Q658

A style of API where URLs are resources, such as `/users/42`, and HTTP methods are the actions. Each request carries everything the server needs, and the reply is usually JSON.

**Likely follow-ups**

- What makes a good REST design? → Plural nouns, correct status codes, pagination, a consistent error format and versioning.
- How do you paginate? → Offset is simple. Cursor pagination is faster and more stable for large, changing lists.

<a id="be-6"></a>

### BE-6. What is HTTP?

`Web Fundamentals` · Sources: Q359, Q659

HyperText Transfer Protocol is the protocol browsers and servers use to talk. The client sends a request with a method, URL, headers and sometimes a body. The server returns a status code, headers and a body.

**Likely follow-ups**

- HTTP/1.1 vs HTTP/2? → HTTP/2 sends many requests at once over one connection and compresses headers.

<a id="be-7"></a>

### BE-7. What is the difference between HTTP and HTTPS?

`Web Fundamentals` · Sources: Q360, Q660

HTTPS is HTTP with TLS encryption. Nobody in the middle can read or change the data, and a certificate proves the server controls that domain.

**Likely follow-ups**

- Does HTTPS make a site safe? → It protects data in transit only. Bugs such as XSS or SQL injection are still possible.

<a id="be-8"></a>

### BE-8. Name the common HTTP methods.

`Web Fundamentals` · Sources: Q361, Q661

`GET` reads, `POST` creates, `PUT` replaces, `PATCH` updates part and `DELETE` removes.

**Likely follow-ups**

- What is `OPTIONS` for? → It asks what is allowed. Browsers use it for the CORS preflight.

<a id="be-9"></a>

### BE-9. What is the difference between `PUT` and `PATCH`?

`Web Fundamentals` · Sources: Q362, Q662

`PUT` replaces the whole resource. `PATCH` changes only the fields I send.

**Likely follow-ups**

- Is `PATCH` idempotent? → Not guaranteed. Setting a name is, but "add 1" is not.

<a id="be-10"></a>

### BE-10. What does idempotent mean?

`Web Fundamentals` · Sources: Q363, Q663

Sending the same request several times leaves the server in the same state as sending it once. `GET`, `PUT` and `DELETE` are idempotent; `POST` is not.

**[CORRECTED]** The source says the "exact same result". It is the server state that stays the same; the response can differ. A second `DELETE` may return `404`.

**Likely follow-ups**

- How do you make a payment `POST` safe to retry? → Send an idempotency key, save it with a unique constraint, and return the first result for repeats.

<a id="be-11"></a>

### BE-11. What are HTTP status codes?

`Web Fundamentals` · Sources: Q364, Q664

Three-digit numbers that tell the client what happened: 2xx success, 3xx redirect, 4xx client error and 5xx server error.

**Likely follow-ups**

- Which code for too many requests? → `429`.
- `400` vs `422`? → `400` for a malformed request. `422` is often used when the format is right but the values are invalid.

<a id="be-12"></a>

### BE-12. Compare `200`, `201` and `204`.

`Web Fundamentals` · Sources: Q365, Q665

`200` means success, usually with a body. `201` means something was created. `204` means success with no body.

**Likely follow-ups**

- What else should `201` return? → Often a `Location` header or the new object.

<a id="be-13"></a>

### BE-13. Compare `301` and `302`.

`Web Fundamentals` · Sources: Q366, Q666

`301 Moved Permanently` is a permanent redirect, so search engines move to the new URL. `302 Found` is temporary, so they keep the old one.

**Likely follow-ups**

- What are `307` and `308`? → The same ideas, but they guarantee the method stays the same, so a `POST` stays a `POST`.

<a id="be-14"></a>

### BE-14. Compare `400`, `401`, `403` and `404`.

`Web Fundamentals` · Sources: Q367, Q667

`400 Bad Request` means the request is invalid. `401 Unauthorized` means the user is not logged in. `403 Forbidden` means the user is known but not allowed. `404 Not Found` means it does not exist.

**Likely follow-ups**

- Why return `404` instead of `403` sometimes? → To avoid revealing that a private resource exists.

<a id="be-15"></a>

### BE-15. Compare `500`, `502` and `503`.

`Web Fundamentals` · Sources: Q368, Q668

`500 Internal Server Error` is an unexpected error in the server. `502 Bad Gateway` means a proxy got a bad response from the server behind it. `503 Service Unavailable` means the service is overloaded or under maintenance.

**Likely follow-ups**

- What is `504`? → The proxy waited too long for the server behind it.
- You see `502` after a deploy. What do you check? → Whether the app is running and listening on the port the proxy expects, then its logs.

<a id="be-16"></a>

### BE-16. What are request and response headers?

`Web Fundamentals` · Sources: Q369, Q669

Extra information sent as name and value pairs, such as `Content-Type`, `Authorization` and `Cache-Control`.

**Likely follow-ups**

- `Content-Type` vs `Accept`? → `Content-Type` describes the body being sent. `Accept` says what the client wants back.

<a id="be-17"></a>

### BE-17. What is JSON?

`Web Fundamentals` · Sources: Q370, Q670

JavaScript Object Notation is a light text format for data, such as `{"name": "Ada"}`. It is the most common format for APIs.

**Likely follow-ups**

- What can JSON not store? → Functions, `undefined`, dates as real dates, and comments.

<a id="be-18"></a>

### BE-18. Why is HTTP called stateless?

`Web Fundamentals` · Sources: Q371, Q671

The server does not remember earlier requests. Each request must carry its own identity, such as a cookie or token.

**Likely follow-ups**

- Why is this useful? → Any server can handle any request, so scaling is easier.

<a id="be-19"></a>

### BE-19. What is a session?

`Web Fundamentals` · Sources: Q372, Q672

A record on the server that a user is logged in. The browser keeps only a session ID in a cookie.

**Likely follow-ups**

- Where do you store sessions with several servers? → In a shared store such as Redis.

<a id="be-20"></a>

### BE-20. Compare session-based and token-based authentication.

`Web Fundamentals` · Sources: Q373, Q673

With sessions, the server stores the login and the browser holds an ID, so it is easy to log someone out. With tokens such as JWT, the server signs a token and only checks the signature, so no lookup is needed and it scales easily. The weak point of JWT is that it stays valid until it expires.

**Likely follow-ups**

- How do you log out a JWT user? → Use a short-lived access token with a refresh token stored on the server, and revoke the refresh token.
- Is a JWT encrypted? → No. A normal JWT is only signed, and anyone can read it. Never put secrets in it.

<a id="be-21"></a>

### BE-21. What is the difference between authentication and authorization?

`Web Fundamentals` · Sources: Q374, Q674

Authentication checks who you are, for example by login. Authorization checks what you are allowed to do, for example admin or customer.

**Likely follow-ups**

- How does NestJS do it? → With guards: one verifies the token, and another checks the role set by a decorator.

<a id="be-22"></a>

### BE-22. Why are passwords hashed instead of encrypted?

`Web Fundamentals` · Sources: Q375, Q675

Encryption can be reversed with the key, so a stolen key exposes every password. A hash is one-way. I use a slow algorithm such as bcrypt or Argon2, with a different salt for each user.

**[CORRECTED]** The source says attackers "can't reverse" the passwords. They cannot reverse a hash, but they can guess weak passwords and compare. That is why the algorithm must be slow.

**Likely follow-ups**

- Why not SHA-256? → It is too fast, so attackers can try huge numbers of guesses.
- What does a salt do? → It makes equal passwords give different hashes and defeats precomputed tables.

<a id="be-23"></a>

### BE-23. What is CORS?

`Frontend` `Web Fundamentals` · Sources: Q049, Q103, Q376, Q676

CORS stands for Cross-Origin Resource Sharing. By default, a browser stops JavaScript from reading a response from a different origin, which means a different protocol, domain or port. CORS lets the server allow certain origins with headers such as `Access-Control-Allow-Origin`. For methods like `PUT` or for JSON bodies, the browser first sends an `OPTIONS` preflight request.

**[CORRECTED]** The source says CORS blocks requests. The blocking rule is the same-origin policy, and CORS relaxes it. A simple request may still reach the server; the browser only hides the response.

**Likely follow-ups**

- Why does it work in Postman but not in the browser? → Only browsers enforce CORS.
- How do you send cookies cross-origin? → `credentials: 'include'` on the client, and on the server `Access-Control-Allow-Credentials: true` with an exact origin, not `*`.

<a id="be-24"></a>

### BE-24. What are XSS and CSRF?

`Web Fundamentals` · Sources: Q377, Q677

In XSS (Cross-Site Scripting), an attacker gets their JavaScript to run on my page. I prevent it by escaping output, cleaning any user HTML and using a Content Security Policy. In CSRF (Cross-Site Request Forgery), another site makes the user's browser send a request with their cookies. I prevent it with `SameSite` cookies and CSRF tokens.

**Likely follow-ups**

- Does React prevent XSS? → It escapes text by default, but `dangerouslySetInnerHTML` and unsafe URLs can still cause it.
- Does `HttpOnly` stop XSS? → No. It only stops the script from reading that cookie.

<a id="be-25"></a>

### BE-25. What is MVC architecture?

`Web Fundamentals` · Sources: Q378, Q678

Model, View, Controller. The model handles data and rules, the view shows it, and the controller receives the request and connects the two.

**Likely follow-ups**

- How does NestJS compare? → It has controllers for requests, services for business logic and modules to group them. The view is usually a separate frontend.

<a id="sec-db"></a>

## 12. Databases and SQL

<a id="db-1"></a>

### DB-1. What is a database?

`Web Fundamentals` · Sources: Q379, Q679

An organised store of data that can be searched, updated and managed quickly and safely.

**Likely follow-ups**

- Why not just use files? → Databases handle many users at once, searching, rules and crash recovery.

<a id="db-2"></a>

### DB-2. What is the difference between DBMS and RDBMS?

`Web Fundamentals` · Sources: Q380, Q680

A DBMS is any software that manages data. An RDBMS is one that stores it in related tables, such as PostgreSQL or MySQL.

**Likely follow-ups**

- Is MongoDB an RDBMS? → No, it is a document database.

<a id="db-3"></a>

### DB-3. Compare SQL and NoSQL.

`Web Fundamentals` · Sources: Q381, Q681

SQL databases use tables with a fixed schema, joins and strong transactions, so they fit orders and payments. NoSQL databases such as MongoDB have a flexible structure and are easier to spread over many servers, so they fit changing or document-shaped data. I choose by how the data is related and how it will be read.

**Likely follow-ups**

- Does MongoDB support transactions? → Yes, across documents since version 4.0. A single-document write is always atomic.
- When do you embed and when do you reference in MongoDB? → Embed data that is read together and stays small. Reference data that is large, shared or keeps growing.
- Can PostgreSQL store JSON? → Yes, with `JSONB`, which can be indexed.

<a id="db-4"></a>

### DB-4. What are tables, rows and columns?

`Web Fundamentals` · Sources: Q382, Q682

A table holds one kind of thing, such as users. A row is one user. A column is one detail, such as email.

**Likely follow-ups**

- What are these called in MongoDB? → Collection, document and field.

<a id="db-5"></a>

### DB-5. What is a primary key?

`Web Fundamentals` · Sources: Q383, Q683

A column, or set of columns, that identifies each row. It must be unique and cannot be null.

**Likely follow-ups**

- UUID or auto-increment? → Auto-increment is small and fast. A UUID is hard to guess and can be created anywhere, but it is larger.

<a id="db-6"></a>

### DB-6. What is a foreign key?

`Web Fundamentals` · Sources: Q384, Q684

A column that points to a key in another table, such as `orders.user_id`. The database then refuses an order for a user who does not exist.

**Likely follow-ups**

- What does `ON DELETE CASCADE` do? → Deleting the parent also deletes its children. Use it carefully.
- Does PostgreSQL index foreign keys automatically? → No. Add the index yourself if you join or filter on them.

<a id="db-7"></a>

### DB-7. Compare primary key and unique key.

`Web Fundamentals` · Sources: Q385, Q685

A table has one primary key, and it cannot be null. It can have many unique keys, and they usually allow null.

**Likely follow-ups**

- How many nulls can a unique column hold? → In PostgreSQL and MySQL, many. In SQL Server, one.

<a id="db-8"></a>

### DB-8. What are candidate and composite keys?

`Web Fundamentals` · Sources: Q386, Q686

A candidate key is any column or set of columns that could be the primary key, such as an ID or an email. A composite key uses two or more columns together, such as student and course.

**Likely follow-ups**

- Where do you use a composite key? → In a join table for a many-to-many relationship.

<a id="db-9"></a>

### DB-9. What are constraints?

`Web Fundamentals` · Sources: Q387, Q687

Rules that keep data valid: `NOT NULL`, `UNIQUE`, `PRIMARY KEY`, `FOREIGN KEY` and `CHECK`. `DEFAULT`, which sets a starting value, is usually listed with them.

**Likely follow-ups**

- Why not check only in code? → Two requests at the same moment can both pass a check in code. The database constraint is the final guard.

<a id="db-10"></a>

### DB-10. What are DDL, DML, DCL and TCL?

`Web Fundamentals` · Sources: Q388, Q688

DDL changes structure: `CREATE`, `ALTER`, `DROP`, `TRUNCATE`. DML works with data: `SELECT`, `INSERT`, `UPDATE`, `DELETE`. DCL controls access: `GRANT`, `REVOKE`. TCL controls transactions: `COMMIT`, `ROLLBACK`, `SAVEPOINT`.

**Likely follow-ups**

- What is DQL? → Some books put `SELECT` in its own group, Data Query Language.

<a id="db-11"></a>

### DB-11. Compare `DELETE`, `TRUNCATE` and `DROP`.

`Web Fundamentals` · Sources: Q389, Q689

`DELETE` removes chosen rows and can use `WHERE`. `TRUNCATE` quickly removes all rows but keeps the table. `DROP` removes the table itself.

**[CORRECTED]** The source implies that only `DELETE` can be rolled back and that `TRUNCATE` always resets the counter. In PostgreSQL, `TRUNCATE` and `DROP` can also be rolled back inside a transaction, and `TRUNCATE` resets the counter only with `RESTART IDENTITY`. MySQL behaves as the source says.

**Likely follow-ups**

- Do `DELETE` triggers run on `TRUNCATE`? → No, row-level delete triggers do not.

<a id="db-12"></a>

### DB-12. What is the difference between `WHERE` and `HAVING`?

`Web Fundamentals` · Sources: Q390, Q690

`WHERE` filters rows before grouping. `HAVING` filters groups after `GROUP BY`, so it can use `COUNT` or `SUM`.

**Likely follow-ups**

- In what order does a query logically run? → `FROM`, `WHERE`, `GROUP BY`, `HAVING`, `SELECT`, `ORDER BY`, `LIMIT`.

<a id="db-13"></a>

### DB-13. What does `GROUP BY` do?

`Web Fundamentals` · Sources: Q391, Q691

It puts rows with the same value together so I can calculate one result per group, such as the number of orders per customer.

```sql
SELECT customer_id, COUNT(*) AS orders
FROM orders
GROUP BY customer_id;
```

**Likely follow-ups**

- Which columns can you select? → The grouped columns and aggregates.

<a id="db-14"></a>

### DB-14. What does `ORDER BY` do?

`Web Fundamentals` · Sources: Q392, Q692

It sorts the result, ascending by default or descending with `DESC`.

**Likely follow-ups**

- Is there an order without it? → No. The database may return rows in any order.

<a id="db-15"></a>

### DB-15. What are aggregate functions?

`Web Fundamentals` · Sources: Q393, Q693

Functions that turn many rows into one value: `COUNT`, `SUM`, `AVG`, `MIN` and `MAX`.

**Likely follow-ups**

- `COUNT(*)` vs `COUNT(column)`? → The first counts all rows. The second skips nulls.

<a id="db-16"></a>

### DB-16. What is a `JOIN`?

`Web Fundamentals` · Sources: Q394, Q694

It combines rows from two tables using a related column, such as orders with their customers.

**Likely follow-ups**

- What makes a join slow? → Often a missing index on the join column. Check with `EXPLAIN ANALYZE`.

<a id="db-17"></a>

### DB-17. Compare `INNER`, `LEFT`, `RIGHT` and `FULL` joins.

`Web Fundamentals` · Sources: Q395, Q695

`INNER` returns only matching rows. `LEFT` returns all rows from the left table, with nulls where there is no match. `RIGHT` is the opposite. `FULL` returns everything from both.

**Likely follow-ups**

- How do you find customers with no orders? → `LEFT JOIN orders o ON o.customer_id = c.id WHERE o.id IS NULL`.
- Which one does MySQL not have? → `FULL JOIN`.

<a id="db-18"></a>

### DB-18. What is a self join?

`Web Fundamentals` · Sources: Q396, Q696

Joining a table to itself with two aliases. The usual example is employees and their managers in one table.

```sql
SELECT e.name, m.name AS manager
FROM employees e
LEFT JOIN employees m ON m.id = e.manager_id;
```

**Likely follow-ups**

- Why `LEFT JOIN` here? → To keep the top boss, who has no manager.

<a id="db-19"></a>

### DB-19. Compare `UNION` and `UNION ALL`.

`Web Fundamentals` · Sources: Q397, Q697

Both put the results of two queries together. `UNION` removes duplicates. `UNION ALL` keeps them and is faster.

**Likely follow-ups**

- What must match? → The number of columns and compatible types.

<a id="db-20"></a>

### DB-20. What is a subquery?

`Web Fundamentals` · Sources: Q398, Q698

A query inside another query, for example to compare each salary with the average.

**Likely follow-ups**

- What is a correlated subquery? → One that uses a value from the outer query, so it may run once per row. A join is often faster.
- `IN` vs `EXISTS`? → `EXISTS` only checks for a match. `NOT IN` gives surprising results if the list contains null, so prefer `NOT EXISTS`.

<a id="db-21"></a>

### DB-21. How do you find the second highest salary?

`Web Fundamentals` · Sources: Q399, Q699

I take the highest salary that is lower than the maximum. For the Nth highest, I use `DENSE_RANK`.

```sql
SELECT MAX(salary) FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);

-- Nth highest
SELECT DISTINCT salary FROM (
  SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
  FROM employees
) t WHERE rnk = 2;
```

**Likely follow-ups**

- `RANK` vs `DENSE_RANK` vs `ROW_NUMBER`? → For salaries 100, 100, 90: `RANK` gives 1, 1, 3; `DENSE_RANK` gives 1, 1, 2; `ROW_NUMBER` gives 1, 2, 3.
- How do you do it per department? → Add `PARTITION BY department_id`.

<a id="db-22"></a>

### DB-22. How do you find duplicate rows?

`Web Fundamentals` · Sources: Q400, Q700

Group by the column and keep the groups with more than one row.

```sql
SELECT email, COUNT(*) FROM users
GROUP BY email HAVING COUNT(*) > 1;
```

**Likely follow-ups**

- How do you delete duplicates but keep one? → `DELETE FROM users a USING users b WHERE a.email = b.email AND a.id > b.id;` in PostgreSQL.
- How do you stop them coming back? → Add a unique constraint.

<a id="db-23"></a>

### DB-23. What is normalization?

`Web Fundamentals` · Sources: Q401, Q701

Organising tables so each fact is stored in one place. This avoids repeated data and mistakes when updating.

**Likely follow-ups**

- Give an example. → Store the customer's phone once in `customers`, not on every order.

<a id="db-24"></a>

### DB-24. Explain 1NF, 2NF and 3NF.

`Web Fundamentals` · Sources: Q402, Q702

1NF: each cell has one value, with no lists. 2NF: every other column depends on the whole key, not part of it. 3NF: columns depend only on the key, not on another non-key column. A short way to say it: the key, the whole key, and nothing but the key.

**Likely follow-ups**

- Give a 3NF violation. → Storing both `pincode` and `city` in orders, because the city depends on the PIN code.

<a id="db-25"></a>

### DB-25. What is denormalization?

`Web Fundamentals` · Sources: Q403, Q703

Adding some repeated data on purpose so that reads are faster and need fewer joins.

**Likely follow-ups**

- Give a good example. → Saving the item name and price on the order. It also keeps the price correct as it was at the time of purchase.
- What is the cost? → You must keep the copies in sync.

<a id="db-26"></a>

### DB-26. What is an index? What are its drawbacks?

`Web Fundamentals` · Sources: Q404, Q704

An index is a separate structure, usually a B-tree, that finds rows without reading the whole table, like the index of a book. It takes extra space and makes inserts, updates and deletes slower.

**Likely follow-ups**

- Why might the database ignore an index? → The table is small, most rows match, or the column is wrapped in a function such as `LOWER(email)`.
- Does column order matter in a composite index? → Yes. An index on `(status, created_at)` helps filter by status, but not well for `created_at` alone.

<a id="db-27"></a>

### DB-27. What are ACID properties?

`Web Fundamentals` · Sources: Q405, Q705

Atomicity: all or nothing. Consistency: the rules always hold. Isolation: transactions running together do not disturb each other. Durability: saved data survives a crash.

**Likely follow-ups**

- What is the default isolation level in PostgreSQL? → Read Committed. MySQL InnoDB uses Repeatable Read.

<a id="db-28"></a>

### DB-28. What is a transaction?

`Web Fundamentals` · Sources: Q406, Q706

Several operations treated as one unit. Either all are saved with `COMMIT` or all are undone with `ROLLBACK`. For example, creating an order and its items together.

**Likely follow-ups**

- What is a deadlock? → Two transactions wait for each other's locks. The database cancels one. Lock rows in the same order and retry.
- Should you call an external API inside a transaction? → No. It holds locks while waiting for the network.

<a id="db-29"></a>

### DB-29. What is a view?

`Web Fundamentals` · Sources: Q407, Q707

A saved query that I can use like a table. It simplifies complex joins and can hide private columns.

**Likely follow-ups**

- View vs materialized view? → A view runs the query each time. A materialized view stores the result and must be refreshed.

<a id="db-30"></a>

### DB-30. What is SQL injection and how do you prevent it?

`Web Fundamentals` · Sources: Q408, Q708

An attacker puts SQL into user input, such as `' OR '1'='1`, to change the query. I prevent it with parameterized queries, so input is always treated as data. ORMs do this by default.

```js
// Safe
await db.query('SELECT * FROM users WHERE email = $1', [email]);
```

**Likely follow-ups**

- Can it happen with an ORM? → Yes, if you build raw query strings from input.
- Does MongoDB have a similar problem? → Yes, operator injection such as `{ "$gt": "" }`. Validate that the input is a string.

<a id="sec-do"></a>

## 13. DevOps and Tooling

<a id="do-1"></a>

### DO-1. Git: `merge` vs `rebase`, and how do you resolve conflicts?

`Frontend` · Sources: Q053, Q107

`merge` joins two branches and keeps the history as it happened, usually with a merge commit. `rebase` moves my commits on top of the latest target branch and gives a straight history, but it rewrites commits, so I never rebase a branch that others use. For a conflict, I run `git status` to find the files, open them, choose the right code, remove the markers, run the tests, then `git add` and commit, or `git rebase --continue`.

**[CORRECTED]** The source says merge always creates a merge commit. If the target branch has no new commits, Git does a fast-forward and creates none, unless you use `--no-ff`.

**Likely follow-ups**

- What is squash merge? → It combines all branch commits into one on the main branch.
- `git reset` vs `git revert`? → `reset` moves the branch back and rewrites history. `revert` adds a new commit that undoes a change, so it is safe on shared branches.
- How do you push after a rebase? → `git push --force-with-lease`, only on your own branch.

<a id="sec-pd"></a>

## 14. Project Deep Dive (Delivery App)

<a id="pd-1"></a>

### PD-1. Where exactly did you use BullMQ in this project?

`Full-Stack` · Sources: Q709

**[ADDED]** BullMQ fits work that should not make the user wait. In a delivery app that is usually: sending push notifications, emails or SMS after an order changes, a delayed job that acts if no driver accepts in time, and heavier work such as invoices or payouts. The API saves the order, adds a job and replies quickly. A separate worker does the job.

**Check against your project:** list only the queues you really created, with their names and what each worker does.

**Likely follow-ups**

- What do you put in the job data? → Only IDs, such as `orderId`. The worker reads fresh data from the database.
- Does the worker run in the same process as the API? → It can, but a separate process is better, because heavy jobs then do not slow the API and each side scales alone.

<a id="pd-2"></a>

### PD-2. Why did you use BullMQ instead of just running async functions or `setTimeout` in your Node.js server?

`Full-Stack` · Sources: Q719

**[ADDED]** An async function or `setTimeout` lives only in the memory of one process. If the server restarts, the work is lost, and there are no retries. BullMQ keeps jobs in Redis, so they survive an app restart. It also gives retries with backoff, delayed jobs, a concurrency limit and a record of failures, and several workers can share the load.

```ts
await queue.add(
  'driver-timeout',
  { orderId },
  {
    delay: 60_000,
    attempts: 5,
    backoff: { type: 'exponential', delay: 2000 },
    jobId: `driver-timeout-${orderId}`, // avoids adding it twice
  },
);
```

**Check against your project:** say which feature you used most: delay, retry or concurrency.

**Likely follow-ups**

- What if Redis itself restarts? → Jobs survive only if Redis persistence is on, for example AOF.
- Why not RabbitMQ or Kafka? → For one Node.js app that already uses Redis, BullMQ is simpler. Kafka suits very high-volume event streams with many consumers.

<a id="pd-3"></a>

### PD-3. Why did you use both sockets and Firebase notifications instead of just one?

`Full-Stack` · Sources: Q710, Q721

**[ADDED]** They cover different situations. A socket works while the app or tab is open and connected, so it is right for live tracking and dashboards. When the app is closed or in the background, the socket is gone, so Firebase Cloud Messaging reaches the device through the operating system. FCM is not suitable for live location, because delivery can be delayed and is not guaranteed.

**Check against your project:** give one real example of each, such as "new order while the vendor's app is closed".

**Also asked as:** Since you already have WebSockets working, why did you also integrate Firebase Cloud Messaging (FCM)?

**Likely follow-ups**

- How do you avoid showing the same alert twice? → Put the same event ID in both messages and ignore one already seen. Do not show a push if the app is open.
- Where do you store FCM tokens? → One row per device linked to the user. Update it when it changes and delete it on logout or when FCM says it is invalid.

<a id="pd-4"></a>

### PD-4. How do you coordinate sockets and FCM for a new order or a driver ping, and how do you detect dead sockets?

`Full-Stack` · Sources: Q732

**[ADDED]** The order is saved first, so the database is the truth and messages are only alerts. For an important event, the server emits on the socket and waits a few seconds for an acknowledgement. If none comes, it sends FCM. For a vendor's new order, sending both at once with the same event ID is also reasonable. Dead sockets are found by heartbeat: Socket.IO sends a ping, and if no pong arrives in time, it closes the connection.

```ts
try {
  await socket.timeout(5000).emitWithAck('order:new', { eventId, orderId });
} catch {
  await notifications.add('fcm', { eventId, userId, orderId });
}
```

**Check against your project:** say whether you really use acknowledgements, or send both every time.

**Likely follow-ups**

- How long can a dead socket go unnoticed? → With Socket.IO defaults, up to about 45 seconds: a 25-second ping interval plus a 20-second timeout.
- What if the vendor ignores the order? → A delayed job alerts again, then cancels or escalates after a time limit.

<a id="pd-5"></a>

### PD-5. How do you make sure live rider location updates go only to that specific customer?

`Full-Stack` · Sources: Q711

**[ADDED]** Each order has its own room, such as `order:123`. When a customer asks to join, the server checks from the database that this order belongs to them. When a rider sends a location, the server checks that this rider is assigned to the order, then emits only to that room. The client never decides who receives the data.

```ts
socket.on('order:join', async (orderId, ack) => {
  const order = await orders.findById(orderId);
  if (!order || order.customerId !== socket.data.userId) {
    return ack({ ok: false });
  }
  socket.join(`order:${orderId}`);
  ack({ ok: true });
});
```

**Check against your project:** confirm that the ownership check exists in your join handler. If it does not, add it before the interview.

**Likely follow-ups**

- When should tracking stop? → When the order is delivered or cancelled: remove everyone from the room and reject later updates.
- Should the customer see the rider before pickup? → That is a product and privacy choice, but share the location only while the order is active.

<a id="pd-6"></a>

### PD-6. Why did you choose WebSockets over regular HTTP polling for live order tracking, and how did you use Socket rooms to isolate each order?

`Full-Stack` · Sources: Q720

**[ADDED]** With polling, every client asks again and again even when nothing changed, which wastes requests and still adds delay. A WebSocket stays open, so the server sends an update as soon as it has one. Each order has its own room, and an update for an order goes only to sockets in that room. Details of the room check are in [PD-5](#pd-5).

**Check against your project:** say how often riders send their location and why you chose that interval.

**Likely follow-ups**

- When is polling the better choice? → For data that changes rarely, or as a fallback when sockets are blocked.
- What about Server-Sent Events? → They are simpler and one-way, from server to client. They would work for the customer's view, but riders also send data, so sockets fit both.
- Socket.IO vs plain WebSocket? → Socket.IO adds reconnection, rooms, acknowledgements and a fallback, but needs its own client.

<a id="pd-7"></a>

### PD-7. How do you handle authentication and role-based access across the User, Vendor, Delivery and Admin panels, including admin routes and the WebSocket connection?

`Full-Stack` · Sources: Q713, Q722

**[ADDED]** After login the user gets a token that contains their ID and role. On the backend, one guard verifies the token and another checks the role for each route, so an admin API rejects a vendor with 403. The Next.js side also redirects users away from admin pages, but that is only for a good experience; the API check is the real protection. For sockets, the token is verified during the connection, and permission is checked again on each join or event.

```ts
@Roles('admin')
@UseGuards(JwtAuthGuard, RolesGuard)
@Get('vendors/pending')
listPending() { /* ... */ }
```

**Check against your project:** log in as a normal user and call an admin API directly in Postman. It must return 403.

**Also asked as:** How did you stop a normal user or vendor from opening the Admin panel routes? / How do you handle authentication and Role-Based Access Control (RBAC) across your User, Vendor, Delivery, and Admin panels—including securing the WebSocket connection?

**Likely follow-ups**

- Why is hiding the admin button not enough? → Anyone can open the URL or call the API directly.
- Can you rely only on Next.js middleware? → No. It has had a bypass bug (CVE-2025-29927), so check again where the data is read. In Next.js 16 the file is called `proxy`.
- What if a role changes while the token is still valid? → Use short-lived tokens, or check the role in the database for sensitive actions.

<a id="pd-8"></a>

### PD-8. How do you stop a user from subscribing to someone else's order room or escalating privileges?

`Full-Stack` · Sources: Q735

**[ADDED]** I never trust an ID or role sent by the client. The user ID comes from the verified token. Before joining a room, the server checks that this user is the customer, the vendor or the assigned driver of that order. The same ownership check applies to REST routes, because a role check alone does not stop one customer from reading another's order. To prevent escalation, input validation drops fields like `role`, and only admins can change roles.

**Check against your project:** try to open another user's order by changing the ID in the URL and in the socket event.

**Likely follow-ups**

- What is this attack called? → IDOR, or broken object-level authorization. It is number one on the OWASP API Security list.
- Are random UUIDs enough? → No. They make guessing harder, but you still need the ownership check.
- How does NestJS drop extra fields? → `ValidationPipe` with `whitelist: true`.

<a id="pd-9"></a>

### PD-9. Walk me through your database schema and the order status lifecycle from placing an order to delivery.

`Full-Stack` · Sources: Q723

**[ADDED]** The main tables are users with a role, vendors, drivers, menu items, orders, order items, payments and an order status history. An order links to one customer, one vendor and, later, one driver. Order items store the name and price at the time of purchase, so later menu changes do not affect old orders. A typical lifecycle is:

`PLACED → ACCEPTED → PREPARING → READY → PICKED_UP → DELIVERED`, with `REJECTED` and `CANCELLED` as exits.

The server allows only valid next steps, and each change is saved with a time and the person who made it.

```sql
UPDATE orders SET status = 'PREPARING'
WHERE id = $1 AND vendor_id = $2 AND status = 'ACCEPTED';
-- 0 rows updated means the step was not allowed
```

**Check against your project:** replace these names with your real tables and statuses, and practise drawing them in two minutes.

**Likely follow-ups**

- When is the driver assigned? → It can happen while food is being prepared, so many designs keep `driver_id` separate from the main status.
- Which indexes would you add? → `(customer_id, created_at)`, `(vendor_id, status)` and `(driver_id, status)`.
- Why store money as an integer? → Floats have rounding errors. Store paise as an integer, or use `NUMERIC`.

<a id="pd-10"></a>

### PD-10. How does a new vendor go from signup to receiving orders? How did you model that workflow and secure the documents?

`Full-Stack` · Sources: Q715, Q737

**[ADDED]** I would model it as clear states: `DRAFT → SUBMITTED → UNDER_REVIEW → APPROVED` or `REJECTED` with a reason, so the vendor can fix and resubmit. The vendor adds business details, documents, bank details and a menu. An admin reviews them, and each decision is saved with who made it and when. A vendor receives orders only if they are approved and open, and the server checks this in the vendor list and again when the order is created. KYC files stay in private storage and open only through short-lived signed links.

**Check against your project:** check whether order creation really tests the vendor's approval, not just the listing page.

**Also asked as:** When a new vendor signs up, how do they go from pending to actually receiving orders? / Vendor onboarding involves KYC documents, bank details, menu creation, and Admin review. How did you model that workflow and secure uploaded documents?

**Likely follow-ups**

- How do you protect bank details? → Encrypt them, show only the last four digits, limit who can read them and log each access.
- What if an approved vendor changes a bank account? → Send that change for review again and hold payouts until it is approved.
- Is `approved` as a boolean enough? → No. It cannot show pending, rejected or suspended.

<a id="pd-11"></a>

### PD-11. How do you handle image and KYC document uploads during vendor onboarding, and how does Admin approval block unverified vendors?

`Full-Stack` · Sources: Q716, Q726

**[ADDED]** The backend checks the user and gives a short-lived signed upload link. The browser uploads directly to storage such as S3 or Cloudinary, so large files do not pass through the API. The database stores only the file key. The server limits size and checks the real file type. Menu images are public through a CDN, but KYC files are private. Until an admin approves, the vendor stays pending and cannot receive orders; that flow is in [PD-10](#pd-10).

**Check against your project:** say which storage you used and whether files went through your server (for example with Multer) or directly to storage.

**Also asked as:** How are you handling image and document uploads during vendor onboarding? / During vendor onboarding, how did you handle uploading KYC documents and menu images, and how does Admin approval prevent unverified vendors from receiving orders?

**Likely follow-ups**

- Why not store files in the database? → It makes the database large and backups slow. Object storage is cheaper and made for files.
- How do you check the real file type? → Read the first bytes of the file. The extension and the browser's MIME type can be faked.
- What about files that were uploaded but never submitted? → Clean them with a storage lifecycle rule or a scheduled job.

<a id="pd-12"></a>

### PD-12. If a customer or rider refreshes the page or loses internet mid-delivery, how does the UI sync back to the latest status and location?

`Full-Stack` · Sources: Q717, Q728

**[ADDED]** The screen must never depend only on past socket events. The order status is in the database and the last location is in Redis or the database. On load or reconnect, the client authenticates, joins the order room again and then fetches the current order from the API. After that, live events continue. Each event has a time or version, so the client ignores older ones. During the gap, the UI shows "Reconnecting" and when the location was last updated.

```ts
socket.on('connect', async () => {
  await socket.emitWithAck('order:join', orderId);
  await queryClient.invalidateQueries({ queryKey: ['order', orderId] });
});
```

**Check against your project:** turn Wi-Fi off for 10 seconds during an order and see what really happens.

**Also asked as:** What happens if a customer refreshes the page or loses internet mid-delivery? / If a customer or rider loses internet for 10 seconds or refreshes their browser mid-delivery, how does the UI sync back to the latest order status and location?

**Likely follow-ups**

- Why join the room before fetching? → If you fetch first, an update between the two steps is missed.
- What does the rider app do while offline? → Keep the latest position and send it on reconnect. Old points matter only if you save the route.
- Does Socket.IO resend missed events? → Not by default. Connection state recovery can, but it is not guaranteed, so fetching again is still needed.

<a id="pd-13"></a>

### PD-13. What happens in your BullMQ worker if a background job fails, for instance if Firebase throws an error?

`Full-Stack` · Sources: Q727

**[ADDED]** If the worker function throws, BullMQ marks the attempt as failed. If `attempts` is set, it retries after a delay that grows each time. After the last attempt, the job goes to the failed set, where I can inspect and retry it. I treat errors differently: a timeout or 5xx is retried, but an invalid device token should be deleted and not retried. The order itself is not affected, because the notification is separate.

```ts
new Worker('notifications', async (job) => {
  try {
    await sendPush(job.data);
  } catch (err) {
    if (err.code === 'messaging/registration-token-not-registered') {
      await deleteToken(job.data.token);
      return; // nothing to retry
    }
    throw err; // BullMQ will retry
  }
}, { connection });
```

**Check against your project:** check your `attempts` and `backoff` values. Without `attempts`, a job is tried only once.

**Likely follow-ups**

- What if the push was sent but the worker crashed before finishing? → It may be sent twice. Use an event ID so the client can ignore a repeat.
- How do you notice failures? → Listen to the `failed` event, log it, and alert when the failed count grows. Bull Board gives a simple dashboard.

<a id="sec-sd"></a>

## 15. System Design and Scaling

<a id="sd-1"></a>

### SD-1. What happens if two delivery partners tap Accept on the same order at the same time? How do you guarantee only one wins?

`Full-Stack` · Sources: Q712, Q724, Q733

**[ADDED]** The mistake is to read the order, see it is free and then save, because both drivers can pass that check. Instead I use one atomic update that succeeds only if the order still has no driver. The database locks the row, so the first update wins. The second changes zero rows, and that driver gets "Order already taken" with status 409. Then the server tells the other drivers to remove the request.

```sql
UPDATE orders
SET driver_id = $1, driver_assigned_at = now()
WHERE id = $2 AND driver_id IS NULL AND status IN ('ACCEPTED', 'PREPARING', 'READY')
RETURNING id;
```

```js
// MongoDB version
const order = await Order.findOneAndUpdate(
  { _id: orderId, driverId: null },
  { $set: { driverId } },
  { new: true },
);
if (!order) throw new ConflictException('Order already taken');
```

**Check against your project:** test it. Send two accept requests together with `Promise.all` and confirm that one fails.

**Also asked as:** What happens if two delivery partners tap Accept on the same order at the same time? / What happens if two delivery partners click "Accept Order" at the exact same time? How did you prevent both from getting assigned? / You broadcast a delivery request to five nearby drivers simultaneously. Two drivers tap 'Accept' within 10 milliseconds of each other. How does your backend guarantee only one wins?

**Likely follow-ups**

- Would a Redis lock work? → `SET key value NX PX 5000` can reduce load, but the lock can expire too early. The database condition is still the final guard.
- What if one driver accepts two orders at once? → Add a rule per driver, such as a partial unique index on `driver_id` for active orders.
- What if the winner's response is lost and they tap again? → If `driver_id` is already theirs, return success.

<a id="sd-2"></a>

### SD-2. Your driver is connected to Node Server A and the customer to Node Server B. How does the customer receive live GPS updates, and what happens when Server A crashes?

`Full-Stack` · Sources: Q729

**[ADDED]** A room exists only in one server's memory, so the servers need a shared channel. With the Socket.IO Redis adapter, Server A publishes the update to Redis, and Server B sends it to the customer in that order's room. If Server A crashes, the driver's app reconnects through the load balancer to another server, authenticates and joins again. The customer's connection to B stays open; they see the last location until updates start again.

```ts
import { createAdapter } from '@socket.io/redis-adapter';
io.adapter(createAdapter(pubClient, subClient));
```

**Check against your project:** if you run only one server, say so honestly, then explain that this is how you would scale it.

**Likely follow-ups**

- Why do you need sticky sessions? → Socket.IO starts with HTTP long polling by default, and all those requests must reach the same server. With WebSocket only, it is not needed.
- Does Redis Pub/Sub guarantee delivery? → No. Missing one GPS point is fine because another follows. Status changes must be saved in the database.
- What if thousands of clients reconnect at once? → Use random delay in the reconnect backoff. Socket.IO's client does this by default.

<a id="sd-3"></a>

### SD-3. A BullMQ worker stalls because the event loop is blocked, and the job is given to a second worker. How do you prevent double-assigning a driver or double-charging?

`Full-Stack` · Sources: Q730

**[ADDED]** BullMQ can run a job more than once, so the job must be safe to repeat. For assignment, I use the conditional update from [SD-1](#sd-1), so a second run changes nothing. For payment, I save a payout record with a unique key per order and send the same idempotency key to the payment provider, so a retry returns the first result. I also reduce stalls by moving heavy CPU work out of the main thread.

```sql
INSERT INTO payouts (order_id, amount, status)
VALUES ($1, $2, 'PENDING')
ON CONFLICT (order_id) DO NOTHING;
```

**Check against your project:** find any job that adds money or changes status and ask, "What if this runs twice?"

**Likely follow-ups**

- Why does a job stall? → The worker must renew a lock in Redis, 30 seconds by default. A blocked event loop cannot renew it, so BullMQ thinks the worker is dead.
- Is a longer lock enough? → It makes this rarer but does not remove it. The job must still be idempotent.
- What if the provider was charged but our update failed? → Keep the record as `PENDING` and confirm with the provider's webhook or a reconciliation job.

<a id="sd-4"></a>

### SD-4. You save an order to the database and then push a job to BullMQ. What if the commit succeeds but the server crashes before `queue.add()`?

`Full-Stack` · Sources: Q731

**[ADDED]** The order exists but nobody is told about it. This is called the dual-write problem, because one transaction cannot cover both the database and Redis. The fix is the transactional outbox. In the same transaction as the order, I insert a row in an `outbox` table. A separate process reads unsent rows, adds the jobs and marks them as sent. If it crashes in the middle, it sends again, so the job must be idempotent.

```sql
BEGIN;
INSERT INTO orders (...) VALUES (...);
INSERT INTO outbox (event_id, type, payload)
VALUES ($1, 'order.placed', $2);
COMMIT;
```

**Check against your project:** if you call `queue.add()` right after saving, say so and offer this as the improvement. That is a strong answer.

**Likely follow-ups**

- Is there a simpler option? → A job that runs every minute, finds orders stuck in `PLACED` and queues them again.
- What if you add the job before the commit? → Then the job may run for an order that does not exist or was rolled back.
- How do several outbox readers avoid the same row? → `SELECT ... FOR UPDATE SKIP LOCKED` in PostgreSQL.

<a id="sd-5"></a>

### SD-5. If 5,000 active drivers send GPS pings every 3 seconds, do you write every ping to the main database?

`Full-Stack` · Sources: Q734

**[ADDED]** No. That is about 1,700 writes per second for data that is old in 3 seconds. I keep only the latest position per driver in Redis, which is fast and in memory, and send it to the customer from there. For history, I save a point about every 30 seconds, or in batches, and only during an active delivery. The phone can also send less often when the driver is not moving.

```ts
await redis.geoadd('drivers:online', lng, lat, driverId);
await redis.set(`driver:${driverId}:last`, JSON.stringify({ lat, lng, ts }), 'EX', 60);
```

**Check against your project:** know your real interval and where each ping goes today.

**Likely follow-ups**

- How do you find nearby drivers? → `GEOSEARCH` in Redis, or PostGIS in PostgreSQL.
- How do you remove offline drivers from the geo set? → Members do not expire on their own. Check the `last` key and remove old drivers with `ZREM`.
- What if Redis loses the data? → New positions arrive within seconds, so it repairs itself.

<a id="sd-6"></a>

### SD-6. If FCM or an SMS/Maps provider is down for 20 minutes at peak time, how do you stop BullMQ retries from filling Redis and delaying dispatch?

`Full-Stack` · Sources: Q738

**[ADDED]** First, I separate the queues and workers, so slow notifications never block order dispatch. Second, I limit retries: a few attempts, exponential backoff with some randomness, and a short timeout on each call. Third, I use a circuit breaker, which stops calling the provider after many failures and tests again later. Fourth, old notifications are dropped, because "driver is arriving" is useless after 20 minutes. Finally, jobs hold only IDs, and finished and failed jobs are removed automatically.

```ts
new Queue('notifications', {
  connection,
  defaultJobOptions: {
    attempts: 4,
    backoff: { type: 'exponential', delay: 5000 },
    removeOnComplete: { count: 1000 },
    removeOnFail: { age: 24 * 3600, count: 5000 },
  },
});
```

**Check against your project:** check whether dispatch and notifications share one queue, and whether `removeOnComplete` is set.

**Likely follow-ups**

- What should Redis `maxmemory-policy` be for BullMQ? → `noeviction`. Otherwise Redis may delete job data. Set a memory alert too.
- What is the fallback if Maps is down? → Use straight-line distance or a cached route, and show the ETA as approximate.
- Can users still get updates while FCM is down? → Yes, through the socket when the app is open, and by SMS for critical messages.

<a id="sec-hr"></a>

## 16. HR and Behavioural

<a id="hr-1"></a>

### HR-1. What was the most annoying bug you had to fix while connecting all four panels?

`Full-Stack` · Sources: Q718

**[ADDED]** Only you can answer this one, so do not memorise an invented story. Pick a real bug and tell it in five short steps, in under a minute:

1. **Problem:** what the user saw.
2. **Search:** how you narrowed it down, such as logs, the network tab or a small test.
3. **Cause:** the real reason, in one sentence.
4. **Fix:** what you changed.
5. **Lesson:** what you now do differently.

To find a real one, look through your commits for "fix" and think about these common areas: a panel not updating until refresh, the same event handled twice, an expired token on the socket, a CORS or cookie problem between panels, or a status name that differed between panels.

**Likely follow-ups**

- How did you make sure it did not come back? → Name a test, a shared type or a check you added.
- What would you do differently now? → Prepare one honest improvement.
- Did you work alone or in a team? → Say clearly which part you did.

<a id="gaps"></a>

## 17. Topics your files do not cover

Your files have no dedicated questions on the topics below. I have not added any, so that this file stays true to your sources. Prepare them separately.

| Topic | What your files have | What to prepare |
|---|---|---|
| Self-introduction and HR | One project question ([HR-1](#hr-1)) | Introduction, why this role, strengths, a conflict, salary, questions to ask |
| DSA | Nothing | Arrays, strings, hash maps, two pointers, sliding window, stacks, recursion, sorting, Big-O |
| NestJS | Nothing direct | Modules, dependency injection, guards, pipes, interceptors, exception filters, request lifecycle |
| Node.js internals | Only the general event loop ([JS-4](#js-4)) | Event loop phases, streams, cluster vs worker threads, error handling |
| MongoDB | A mention in [DB-3](#db-3) | Embedding vs referencing, indexes, aggregation pipeline |
| Redis | Only through BullMQ | Data types, cache-aside, TTL, cache invalidation |
| Docker | Nothing | Image vs container, Dockerfile layers, multi-stage builds, volumes, Compose |
| CI/CD and deployment | Nothing | What happens from push to production, environment variables, rollback |
| TypeScript | One question ([TS-1](#ts-1)) | Utility types, narrowing, generics, `unknown` vs `any` |

`JS.txt` and `QnA.md` both start at section 2, so a section 1 may exist somewhere else. If you find it, it can be added.

<a id="cheat-sheet"></a>

## 18. Last-day cheat sheet

Read this once in the evening and once before the interview.

### JavaScript
- Event loop order: normal code → **all** microtasks (promises) → **one** macrotask (`setTimeout`) → repeat.
- `var` is function-scoped and starts as `undefined`. `let` and `const` are block-scoped with a temporal dead zone.
- Closure: a function that remembers the variables around it. Uses: private data, debounce, factories.
- `this`: decided by the call for regular functions, by the surrounding code for arrows.
- `call`: arguments now. `apply`: array now. `bind`: new function for later.
- `all`: fails fast. `allSettled`: never rejects. `race`: first to finish. `any`: first success.
- Spread is shallow. `structuredClone` is deep.
- Debounce: after the events stop. Throttle: at most once per interval.

### React and Next.js
- Re-render causes: own state, parent render, context change.
- Never mutate state. Create a new array or object.
- `useEffect`: no array = every render, `[]` = mount, `[x]` = when `x` changes. Cleanup runs before the next run and on unmount.
- `React.memo`: component. `useMemo`: value. `useCallback`: function. Measure first.
- Keys: stable IDs, not the index, if the list can change.
- Server data: React Query. Shared UI state: Zustand. Large complex state: Redux Toolkit.
- `fetch` does not reject on 404 or 500. Check `res.ok`.
- SSR: per request. SSG: at build. ISR: static and refreshed. Server Components: no JavaScript sent for them.
- Hydration error: server HTML and first browser render differ.

### HTML and CSS
- Specificity: (IDs, classes, elements), compared left to right.
- `border-box`: width includes padding and border.
- Flexbox: one direction. Grid: rows and columns.
- `justify-content`: main axis. `align-items`: cross axis.
- `absolute`: nearest positioned ancestor. `fixed`: screen. `sticky`: needs `top`, and no `overflow` set on an ancestor.
- Center: `display: grid; place-items: center`.
- `alt=""` for decoration. Contrast 4.5:1. Every input needs a label.

### Web and performance
- URL flow: DNS → TCP and TLS → request → HTML → DOM + CSSOM → render tree → layout → paint → composite.
- LCP ≤ 2.5s, INP ≤ 200ms, CLS ≤ 0.1.
- Cookies: 4KB, sent to the server. `localStorage`: stays. `sessionStorage`: until the tab closes.

### Backend and security
- 200 OK, 201 created, 204 no content, 301 permanent, 302 temporary.
- 400 invalid, 401 who are you, 403 not allowed, 404 not found, 409 conflict, 429 too many requests.
- 500 server bug, 502 bad upstream reply, 503 unavailable, 504 upstream timeout.
- Idempotent: `GET`, `PUT`, `DELETE`. Not `POST`.
- Authentication: who you are. Authorization: what you may do.
- Session: easy to revoke. JWT: easy to scale, hard to revoke, signed but not encrypted.
- XSS: escape output and CSP. CSRF: `SameSite` and tokens. SQL injection: parameterized queries.
- CORS is enforced by browsers only. The server gives permission.
- Passwords: bcrypt or Argon2 with a salt.

### Database
- Query order: `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`.
- `WHERE` filters rows. `HAVING` filters groups.
- `INNER`: matches only. `LEFT`: all of the left table.
- Normal forms: the key, the whole key, nothing but the key.
- Index: faster reads, slower writes, more space.
- ACID: all or nothing, rules hold, no interference, survives a crash.

### Project one-liners
Use only what is true for your project.
- **Two drivers accept:** one conditional update; one row changed wins, zero rows gets 409.
- **BullMQ:** jobs survive a restart, with retries and delays. Jobs can run twice, so make them idempotent.
- **Sockets and FCM:** sockets when the app is open, FCM when it is closed.
- **Room security:** the server checks order ownership before joining.
- **Reconnect:** join the room, fetch the latest state, then continue live.
- **Many servers:** Redis adapter shares room messages.
- **GPS at scale:** latest position in Redis, history saved less often.
- **Crash before the queue:** transactional outbox.
- **Provider down:** separate queues, limited retries, circuit breaker, drop old notifications.

### In the interview
- Answer in one sentence first, then explain, then give an example from your project.
- If you do not know: "I have not used that, but I think it works like this..." Do not bluff.
- When coding, say your plan aloud, start simple, then test an edge case.
- Keep ready: a one-minute introduction, a two-minute project summary, your bug story and two questions for them.
