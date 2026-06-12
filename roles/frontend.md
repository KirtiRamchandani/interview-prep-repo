# Frontend Engineering Interview Guide

[← Roles](./README.md) · [← README](../README.md)

> React, Vue, Angular, vanilla JS/TS, CSS, browser internals, performance, and accessibility.

---

## Interview rounds

| Round | Topics |
|-------|--------|
| JavaScript/TypeScript | Closures, prototypes, async, ES6+ |
| Framework deep dive | React hooks, state, rendering, lifecycle |
| CSS & layout | Flexbox, Grid, responsive, animations |
| System design lite | Component architecture, API integration |
| Coding | DOM manipulation, algorithms (Medium level) |
| Behavioral | [Behavioral guide](../behavioral/README.md) |

---

## JavaScript & TypeScript (40 questions)

| # | Question |
|---|----------|
| 1 | Explain event loop, call stack, task queue, microtask queue |
| 2 | Difference between `var`, `let`, and `const |
| 3 | What is closure? Give a practical example |
| 4 | Explain prototypal inheritance vs classical |
| 5 | `this` binding rules — how does it work in arrow vs regular functions? |
| 6 | Difference between `==` and `===` |
| 7 | Explain hoisting |
| 8 | What is the temporal dead zone? |
| 9 | Promise vs async/await — when to use each |
| 10 | Implement Promise.all from scratch |
| 11 | Implement debounce and throttle |
| 12 | Explain currying with an example |
| 13 | Shallow copy vs deep copy — methods for each |
| 14 | What is event delegation? |
| 15 | Event bubbling vs capturing |
| 16 | What is the difference between null and undefined? |
| 17 | Explain Symbol and its use cases |
| 18 | Generators and iterators — how do they work? |
| 19 | WeakMap vs Map — when to use each |
| 20 | Explain module systems: CommonJS vs ES modules |
| 21 | TypeScript: interface vs type alias |
| 22 | TypeScript: generics — write a generic function |
| 23 | TypeScript: utility types (Partial, Pick, Omit, Record) |
| 24 | TypeScript: discriminated unions |
| 25 | What is strict mode? |
| 26 | Memory leaks in JavaScript — common causes |
| 27 | Explain requestAnimationFrame |
| 28 | Web Workers — use cases and limitations |
| 29 | Service Workers and caching strategies |
| 30 | LocalStorage vs SessionStorage vs Cookies |
| 31 | CORS — what is it and how to handle it |
| 32 | Same-origin policy |
| 33 | Explain JSON.parse reviver/replacer |
| 34 | BigInt — when and why |
| 35 | Optional chaining and nullish coalescing |
| 36 | Proxy and Reflect — use cases |
| 37 | Error handling: try/catch vs .catch() in async |
| 38 | What is tree shaking? |
| 39 | Bundlers: webpack vs Vite vs esbuild |
| 40 | Polyfills vs transpilation |

---

## React (35 questions)

| # | Question |
|---|----------|
| 1 | Virtual DOM — how does reconciliation work? |
| 2 | useState vs useReducer — when to use each |
| 3 | useEffect cleanup and dependency array rules |
| 4 | useMemo vs useCallback — differences and pitfalls |
| 5 | React.memo — when does it help vs hurt? |
| 6 | Controlled vs uncontrolled components |
| 7 | Keys in lists — why not use index? |
| 8 | Lifting state up — explain with example |
| 9 | Context API — pros, cons, when to use |
| 10 | Error boundaries — what they catch and don't |
| 11 | React 18: concurrent features, Suspense, transitions |
| 12 | Server Components vs Client Components |
| 13 | State management: Redux vs Zustand vs Context |
| 14 | Redux data flow: action → reducer → store |
| 15 | Middleware in Redux (thunk, saga) |
| 16 | Custom hooks — design a useFetch hook |
| 17 | Portals — use cases |
| 18 | Refs vs state — when to use refs |
| 19 | forwardRef and useImperativeHandle |
| 20 | Code splitting with React.lazy and Suspense |
| 21 | Performance: React DevTools Profiler |
| 22 | Avoiding unnecessary re-renders |
| 23 | Fragment vs div wrapper |
| 24 | Strict Mode double-invocation in dev |
| 25 | Hydration mismatch errors |
| 26 | Form handling: controlled forms best practices |
| 27 | Testing: React Testing Library philosophy |
| 28 | SSR vs CSR vs SSG vs ISR |
| 29 | Next.js App Router vs Pages Router |
| 30 | CSS-in-JS: styled-components vs Tailwind |
| 31 | Accessibility in React (ARIA, semantic HTML) |
| 32 | Infinite scroll implementation |
| 33 | Drag and drop in React |
| 34 | Internationalization (i18n) approaches |
| 35 | Security: XSS prevention in React |

---

## CSS & Layout (25 questions)

| # | Question |
|---|----------|
| 1 | Flexbox: justify-content vs align-items |
| 2 | CSS Grid vs Flexbox — when to use each |
| 3 | Box model: content-box vs border-box |
| 4 | Specificity and cascade rules |
| 5 | BEM naming convention |
| 6 | Responsive design: mobile-first approach |
| 7 | Media queries and container queries |
| 8 | CSS variables (custom properties) |
| 9 | Position: relative vs absolute vs fixed vs sticky |
| 10 | z-index stacking context |
| 11 | CSS animations vs transitions |
| 12 | transform vs top/left for animations (GPU) |
| 13 | Center a div — 5 methods |
| 14 | CSS preprocessors: Sass/SCSS features |
| 15 | Tailwind CSS utility-first approach |
| 16 | Dark mode implementation strategies |
| 17 | Print stylesheets |
| 18 | CSS containment |
| 19 | will-change property |
| 20 | Font loading strategies (FOIT, FOUT) |
| 21 | CSS modules vs scoped styles |
| 22 | Pseudo-classes vs pseudo-elements |
| 23 | CSS reset vs normalize |
| 24 | Accessibility: color contrast ratios |
| 25 | Critical CSS and above-the-fold optimization |

---

## Browser & Performance (20 questions)

| # | Question |
|---|----------|
| 1 | Critical rendering path |
| 2 | Reflow vs repaint |
| 3 | Core Web Vitals: LCP, FID/INP, CLS |
| 4 | Lazy loading images and components |
| 5 | Code splitting strategies |
| 6 | HTTP/1.1 vs HTTP/2 vs HTTP/3 |
| 7 | Browser caching: Cache-Control headers |
| 8 | CDN — how it works |
| 9 | Image optimization formats (WebP, AVIF) |
| 10 | Prefetch, preload, preconnect |
| 11 | Service Worker caching strategies |
| 12 | Lighthouse audit interpretation |
| 13 | Bundle size analysis |
| 14 | Tree shaking effectiveness |
| 15 | Web Vitals monitoring in production |
| 16 | IndexedDB vs localStorage for large data |
| 17 | Intersection Observer API |
| 18 | ResizeObserver and MutationObserver |
| 19 | Content Security Policy (CSP) |
| 20 | Subresource Integrity (SRI) |

---

## Coding problems (frontend-relevant)

| # | Problem | Platform |
|---|---------|----------|
| 1 | [Flatten nested array](https://leetcode.com/problems/flatten-nested-list-iterator/) | LeetCode |
| 2 | [Implement Promise.all](https://bigfrontend.dev/problem/implement-Promise-all) | BFE.dev |
| 3 | [Debounce](https://bigfrontend.dev/problem/implement-debounce) | BFE.dev |
| 4 | [Throttle](https://bigfrontend.dev/problem/implement-throttle) | BFE.dev |
| 5 | [Deep clone](https://bigfrontend.dev/problem/implement-deep-clone) | BFE.dev |
| 6 | [Event Emitter](https://bigfrontend.dev/problem/create-an-Event-Emitter) | BFE.dev |
| 7 | [Curry](https://bigfrontend.dev/problem/implement-function-currying) | BFE.dev |
| 8 | [TypeScript Pick](https://github.com/type-challenges/type-challenges) | type-challenges |
| 9 | [LRU Cache](https://leetcode.com/problems/lru-cache/) | LeetCode |
| 10 | [Design Twitter](https://leetcode.com/problems/design-twitter/) | LeetCode |

→ Also complete [Master List](../coding/MASTER-LIST.md) problems 1–60

---

## Best resources

| Resource | Link |
|----------|------|
| GreatFrontEnd | [greatfrontend.com](https://www.greatfrontend.com/) |
| Frontend Interview Handbook | [yangshun/front-end-interview-handbook](https://github.com/yangshun/front-end-interview-handbook) |
| BigFrontEnd.dev | [bigfrontend.dev](https://bigfrontend.dev/) |
| JavaScript.info | [javascript.info](https://javascript.info/) |
| React docs | [react.dev](https://react.dev/) |
