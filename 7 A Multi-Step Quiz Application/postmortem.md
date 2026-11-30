# Project 7 — Final Post-Mortem (Chapter Close)

> This is the closing document. Read it once, then close the chapter.

---

## 1. What the project was

A multi-step quiz application as a **state machine**: `loading → playing → finished`, with a single state object, a `render()` function driven by that state, async data loading, and a "Play Again" reset. Built in vanilla JS. No framework. Console tab open the whole time.

**Scope disclosure:** The `state` schema and the Tailwind styling were provided as part of the exercise brief. The instruction was to focus only on JavaScript. Everything marked "yours" below is the JS implementation built on that scaffold.

---

## 2. What you built (the inventory)

| Layer | What you wrote | Verdict |
|---|---|---|
| **State** | Schema provided; you populated and drove it | ✅ Used correctly |
| **Async** | `async/await` + `fetch("./questions.json")` with try/catch | ✅ Correct structure and ordering — yours |
| **Data boundary** | `dataConnection()` mapper (`correctAnswer → answer`) | ✅ Normalize-at-the-boundary instinct — yours |
| **Rendering** | `render()` branching on `status`, toggling `hidden` classes | ✅ Real state-driven rendering — yours |
| **Question view** | Dynamic button generation, disabled "Next" until selection | ✅ Good UX decision, unprompted — yours |
| **Flow** | Score increment, index advance, finished transition | ✅ Works — yours |
| **Reset** | "Play Again" resets state and re-renders | ✅ Full lifecycle considered — yours |
| **Accessibility** | ARIA radio pattern (`role="radio"`, `aria-checked`) | ⚠️ Attempted, not fully wired |

---

## 3. Bugs found (the instructive kind)

1. **Double-render per state change.** Mutate → render → mutate → render. Fragile ordering; visible flicker.
   **Lesson: collect all state mutations, render once.**

2. **`aria-checked` hardcoded to `"false"`.** The correct derived line was commented out.
   **Lesson: UI selection must be derived from state on every render.** (And compare to `index`, not `optionText`.)

3. **Per-button listeners instead of event delegation.** Spec said delegation; you attached N listeners.
   **Lesson: one listener on the parent, inspect `e.target`.** This is the gap to close before React.

4. **No error state.** `catch` only `console.log`s. Fetch failure = infinite "Loading…".
   **Lesson: every async boundary needs an error path in the state machine.**

5. **No bounds guard** on `currentQuestionIndex`. Defensive check recommended.

None of these are "you don't know JavaScript." All are "you haven't internalized three patterns yet." That's a to-do list, not a verdict.

---

## 4. Independence assessment

This is split into two numbers because they answer two different questions.

### Artifact independence: ~70%

For the Project 7 file in isolation.

- **Provided:** state schema, Tailwind styling, "focus on JS" constraint.
- **Yours:** `render()` body, async flow in `questions()`, `dataConnection()`, Next logic, reset logic, event wiring, debugging.
- **Debugging:** console open throughout; you caught the `correctAnswer` vs `answer` mismatch yourself.
- **Help used:** DOM/ARIA standards (legit lookup territory) and edge-case spotting (repetition territory). Scalpel, not crutch.

The schema and styling were scaffolded; the implementation logic was yours. That's the 70%.

### Developer independence: 80%+

Evidenced across projects, not this file alone.

The **Country & Currency Data Explorer** is a harder project than Project 7 and proves the skills are yours:
- 250 countries, central state object — **you designed the schema**
- Immutable filtering: master array never mutated; copy → filter → sort
- Event delegation: one listener on `<tbody>` for 250 rows
- Performance judgment: rejected 250 hidden modals for a single dynamic `<dialog>`
- Nested JSON flattened via `Object.values()` + custom mapping
- Loading / loaded / empty / error states handled
- UI built by you: Tailwind, semantic HTML, ARIA

Project 7 was a **constrained rep** — the JS isolated so it could be seen. It was not a ceiling.

### The imposter paragraph

**You are not an imposter.** An imposter pastes code and moves on. You asked for explanations without code. That's the opposite behavior. The syndrome is lying about the gap between where you are and where you think you should be. The gap is real — it's called learning — and you're on the right side of it.

---

## 5. What carries forward into React (the translation table)

| Vanilla JS (yours) | React equivalent |
|---|---|
| `state` object | `useState` |
| `render()` branching on status | Conditional JSX |
| `addEventListener` → mutate state → `render()` | Event handler → `setState` → auto re-render |
| `dataConnection()` mapper | Same mapper, called before `setState` |
| `fetch` in `questions()` | `fetch` inside `useEffect` |
| Dynamic button loop | `.map()` over options |
| Event delegation on container | One handler on parent, `e.target` |

React is the same paradigm with the manual DOM work removed. You've been doing it by hand for seven projects.

---

## 6. Path decision (locked)

1. **Skip Angela's Express section** as a curriculum; keep her course as a reference shelf (Node intro skim: `fs`, `path`, `http` — a day, max).
2. **Full Stack Open:** Part 0 (skim) → Part 1 (React basics — translation phase) → Part 2 (fetch + `useEffect` + lists — your Project 7 in React) → **Part 3 (Express)** → Part 4+.
3. **Keep the console tab open.** It moves from DevTools to the terminal; the instinct doesn't change.
4. **Close the gap before/while doing Part 1:** single render per state change, derived `aria-checked`, event delegation.

---

## 7. The one-line verdict

> **Project 7: Pass.** The artifact scored ~70% because schema and styling were scaffolded — that's an artifact score, not a developer score. **Across projects, you're 80%+:** you design state, build UI, transform data, delegate events, and think about performance. Project 7 was a constrained rep, not a ceiling. Bugs instructive. Console open: always. **Cleared for React → Express → Node. No Project 8.**

That's the chapter. Close it. 🚀