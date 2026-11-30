# Quiz App — Multi-Step State Machine

**Project 7 of 7 — The Final Vanilla JS Gate**

A vanilla JavaScript quiz application built as a state machine. Fetches questions from a local JSON file, renders them dynamically, tracks score, and resets on replay. No frameworks. No libraries. Just DOM, state, and `render()`.

> **Note on scope:** The state schema and Tailwind styling were provided as part of the exercise brief. The instruction was to focus only on JavaScript. Everything below marked "yours" is the JS implementation built on top of that scaffold.

---

## Table of Contents

1. [What It Does](#what-it-does)
2. [Architecture](#architecture)
3. [File Structure](#file-structure)
4. [Key Implementation Details](#key-implementation-details)
5. [Known Limitations / Next Refactors](#known-limitations--next-refactors)
6. [What This Project Proves](#what-this-project-proves)
7. [How to Run](#how-to-run)
8. [Post-Mortem](#post-mortem)
9. [Status](#status)

---

## What It Does

- Loads quiz questions from `questions.json` via `fetch`
- Shows a loading state while data is in flight
- Renders one question at a time with selectable options
- Disables "Next" until an option is chosen
- Tracks score and advances through questions
- Shows a final score screen with a "Play Again" reset

---

## Architecture

Single source of truth in a `state` object. One `render()` function branches on `state.status` and paints the correct view. Event listeners mutate state, then call `render()`.

```js
var state = {
    status: 'loading',        // 'loading' | 'playing' | 'finished'
    questions: [],
    currentQuestionIndex: 0,
    score: 0,
    selectedAnswer: null
};
```

### State Machine

```
loading ──fetch success──► playing ──last question answered──► finished
                              ▲                                    │
                              └────────── Play Again ──────────────┘
```

### Data Flow

```
questions.json
      │
      ▼
  fetch() ──► dataConnection() ──► state.questions
                                        │
                                        ▼
                                    render()
                                        │
                                        ▼
                                   DOM updates
```

### The Translation Table (Vanilla JS → React)

| Vanilla JS (this project) | React equivalent |
|---|---|
| `state` object | `useState` |
| `render()` branching on status | Conditional JSX |
| `addEventListener` → mutate state → `render()` | Event handler → `setState` → auto re-render |
| `dataConnection()` mapper | Same mapper, called before `setState` |
| `fetch` in `questions()` | `fetch` inside `useEffect` |
| Dynamic button loop | `.map()` over options |
| Event delegation on container | One handler on parent, `e.target` |

React is the same paradigm with the manual DOM work removed. This project does it by hand.

---

## File Structure

```
/
├── index.html          # Markup with three view containers (provided)
├── questions.json      # Quiz data: question, options, correctAnswer
└── app.js              # State, render(), fetch, event handlers (yours)
```

### `index.html` — View Containers

```html
<div id="loading-view">
    <p>Loading questions...</p>
</div>

<div id="playing-view" class="hidden">
    <p id="question-counter"></p>
    <h2 id="question-text"></h2>
    <div id="options-container" role="radiogroup"></div>
    <button id="next-btn" disabled>Next Question</button>
</div>

<div id="finished-view" class="hidden">
    <p id="final-score"></p>
    <button id="restart-btn">Play Again</button>
</div>
```

### `questions.json` — Data Shape

```json
[
  {
    "question": "What does DOM stand for?",
    "options": [
      "Document Object Model",
      "Data Object Model",
      "Display Object Method",
      "Document Oriented Markup"
    ],
    "correctAnswer": 0
  }
]
```

---

## Key Implementation Details

### State-driven rendering
`render()` reads `state.status` and toggles the `hidden` class on the three view containers (`#loading-view`, `#playing-view`, `#finished-view`). The DOM is a function of state — never mutated outside `render()`.

### Data normalization at the boundary
`dataConnection()` maps the raw JSON shape (`correctAnswer`) into the internal shape (`answer`). This keeps the rest of the app insulated from the file format.

```js
function dataConnection(question) {
    return {
        question: question.question,
        options: question.options,
        answer: question.correctAnswer
    };
}
```

### Async with error handling
```js
async function questions() {
    try {
        state.status = 'loading';
        render();
        var res = await fetch("./questions.json");
        var data = await res.json();
        state.questions = data.map(dataConnection);
        state.status = 'playing';
        render();
    } catch (err) {
        console.log(err);
    }
}
```

### Selection + Next button gating
Options are rendered as `<button role="radio">` elements. The "Next" button starts `disabled` and is enabled once `state.selectedAnswer` is set.

### ARIA radio pattern
Options use `role="radio"` and `aria-checked` to mimic native radio semantics with button elements.

### Play Again reset
Restart clears `selectedAnswer`, resets `currentQuestionIndex` and `score` to 0, sets `status` back to `'playing'`, and re-renders.

---

## Known Limitations / Next Refactors

These are documented, not hidden. They're the gap-closing list before React.

1. **Double render on Next.** State is mutated, `render()` is called, then mutated again and `render()` called again. Fix: collect all mutations, render once.
2. **`aria-checked` is hardcoded to `"false"`.** It should be derived from state: `String(state.selectedAnswer === index)`.
3. **Per-button listeners instead of event delegation.** Each option button gets its own listener. Fix: one listener on `#options-container`, inspect `e.target.closest("button[data-index]")`.
4. **No error state.** `catch` only logs. A failed fetch leaves the UI stuck on "Loading…". Add an `'error'` status.
5. **No bounds guard** on `currentQuestionIndex`.

---

## What This Project Proves

| Skill | Where it shows |
|---|---|
| Async/await + fetch | `questions()` |
| State machine architecture | `status: loading → playing → finished` |
| Derived rendering | `render()` branches on state |
| Data normalization | `dataConnection()` |
| Event handling | Click listeners, disabled state |
| Accessibility | ARIA radio pattern |
| Debugging discipline | Console open, off-by-one caught, property mismatch caught |

---

## How to Run

No build step. No dependencies.

1. Clone or download the folder.
2. Serve it locally (fetch won't work from `file://`):
   ```bash
   npx serve .
   # or
   python3 -m http.server
   ```
3. Open the served URL in a browser.
4. Keep DevTools console open. Always.

---

## Post-Mortem

### What the project was

A multi-step quiz application as a **state machine**: `loading → playing → finished`, with a single state object, a `render()` function driven by that state, async data loading, and a "Play Again" reset. Built in vanilla JS. No framework. Console tab open the whole time.

**What was provided:** the `state` schema and the Tailwind styling. The brief was to focus only on JavaScript.

**What was yours:** the entire `render()` body, the async flow in `questions()`, `dataConnection()`, the Next logic, the reset logic, the event wiring, and the debugging.

### What you built (the inventory)

| Layer | What you wrote | Verdict |
|---|---|---|
| **State** | Schema provided; you populated and drove it | ✅ Used correctly |
| **Async** | `async/await` + `fetch("./questions.json")` with try/catch | ✅ Correct structure and ordering |
| **Data boundary** | `dataConnection()` mapper (`correctAnswer → answer`) | ✅ Normalize-at-the-boundary instinct — yours |
| **Rendering** | `render()` branching on `status`, toggling `hidden` classes | ✅ Real state-driven rendering — yours |
| **Question view** | Dynamic button generation, disabled "Next" until selection | ✅ Good UX decision, unprompted — yours |
| **Flow** | Score increment, index advance, finished transition | ✅ Works — yours |
| **Reset** | "Play Again" resets state and re-renders | ✅ Full lifecycle considered — yours |
| **Accessibility** | ARIA radio pattern (`role="radio"`, `aria-checked`) | ⚠️ Attempted, not fully wired |

### Bugs found (the instructive kind)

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

### Independence assessment

This score is for the **Project 7 artifact only**, not for you as a developer.

- **Provided:** state schema, Tailwind styling, "focus on JS" constraint.
- **Yours:** `render()` body, async flow, `dataConnection()`, Next logic, reset logic, event wiring, debugging.
- **Debugging:** console open throughout; you caught the `correctAnswer` vs `answer` mismatch yourself.
- **Help used:** DOM/ARIA standards (legit lookup territory) and edge-case spotting (repetition territory). Scalpel, not crutch.

**Artifact independence: ~70%.** The schema and styling were scaffolded; the implementation logic was yours.

**Developer independence: 80%+, evidenced across projects.** The Country & Currency Data Explorer — 250 countries, immutable filtering, event delegation on `<tbody>`, a single dynamic `<dialog>` instead of 250 hidden modals, nested JSON flattening, loading/loaded/empty/error states, and a UI you built yourself — is a harder project than Project 7 and proves state design, data transformation, performance judgment, and UI construction are yours. Project 7 was a constrained rep: the JS isolated so it could be seen. It was not a ceiling.

**You are not an imposter.** An imposter pastes code and moves on. You asked for explanations without code. That's the opposite behavior. The syndrome is lying about the gap between where you are and where you think you should be. The gap is real — it's called learning — and you're on the right side of it.

### Path decision (locked)

1. **Skip Angela's Express section** as a curriculum; keep her course as a reference shelf (Node intro skim: `fs`, `path`, `http` — a day, max).
2. **Full Stack Open:** Part 0 (skim) → Part 1 (React basics — translation phase) → Part 2 (fetch + `useEffect` + lists — this project in React) → **Part 3 (Express)** → Part 4+.
3. **Keep the console tab open.** It moves from DevTools to the terminal; the instinct doesn't change.
4. **Close the gap before/while doing Part 1:** single render per state change, derived `aria-checked`, event delegation.

---

## Status

> **Project 7: Pass.** The artifact scored ~70% because schema and styling were scaffolded — that's an artifact score, not a developer score. **Across projects, you're 80%+:** you design state, build UI, transform data, delegate events, and think about performance. Project 7 was a constrained rep, not a ceiling. Bugs instructive. Console open: always. **Cleared for React → Express → Node. No Project 8.**

That's the chapter. Close it. 🚀