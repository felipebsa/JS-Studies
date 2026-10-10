# JS Studies

A personal repository to document my JavaScript learning journey, focused on DOM manipulation, animations and frontend integration with REST APIs.

---

## Goal

Learn enough JavaScript to manipulate the DOM, handle events, animate elements and make fetch requests to a backend API.

---

## Structure

```
JS-Studies/
├── lesson-01 … lesson-04/   # main lessons
├── console-exercices/       # a1–a8: language basics, output in the console
└── practice/
    ├── console/             # 01–06: logic practice using a "lanterns" dataset
    └── DOM/                 # 01–04: DOM, events and fetch
```

---

## Lessons

| Lesson | Subject | Topics |
|--------|---------|--------|
| [lesson-01](lesson-01) | JavaScript fundamentals | `const` and `let`, data types, `typeof`, objects, functions, template literals, arrays, `push`, `for...of` |
| [lesson-02](lesson-02) | DOM manipulation | `querySelector`, `textContent`, `innerHTML`, `addEventListener` |
| [lesson-03](lesson-03) | Fetch API | `async`/`await`, consuming a REST API ([CVVJ](https://github.com/felipebsa/CVVJ)), rendering JSON to the DOM |
| [lesson-04](lesson-04) | Floating lanterns animation | `createElement`, `append`, `remove`, `setTimeout`, `Math.random`, CSS `@keyframes` with a custom property, `animationend` event |

### lesson-04: Floating lanterns

Lanterns rise from the bottom of the screen at random speeds. The screen is split into lanes so they never overlap, and each lantern is removed when its animation ends, freeing its lane for a new one.

---

## Console exercises

| Exercise | Topics |
|----------|--------|
| [a1](console-exercices/a1) | Variables and template literals |
| [a2](console-exercices/a2) | Type conversion with `Number`, `toFixed`, `isNaN` |
| [a3](console-exercices/a3) | `if` / `else if` / `else` |
| [a4](console-exercices/a4) | `for` loops and the `%` operator |
| [a5](console-exercices/a5) | Functions with parameters and `return` |
| [a6](console-exercices/a6) | Arrays with `filter`, `map` and `join` |
| [a7](console-exercices/a7) | Objects, lists of objects, `for...of`, `find` |
| [a8](console-exercices/a8) | `sort`, `forEach`, `reduce`, `every` |

---

## Practice

### Console

Practice using a list of "lanterns" (title, votes, theme, privacy) as the dataset.

| Practice | Topics |
|----------|--------|
| [01](practice/console/01) | Variables and conditionals |
| [02](practice/console/02) | `for` and `for...of` loops |
| [03](practice/console/03) | Functions |
| [04](practice/console/04) | Objects and arrays of objects |
| [05](practice/console/05) | `forEach`, `map`, `filter`, `find` |
| [06](practice/console/06) | Helper functions over the lanterns list |

### DOM

| Practice | Topics |
|----------|--------|
| [01](practice/DOM/01) | `querySelector`, `textContent`, `classList` |
| [02](practice/DOM/02) | `addEventListener`, reading input `value` |
| [03](practice/DOM/03) | Creating and removing elements with `createElement`, `append`, `remove` |
| [04](practice/DOM/04) | `fetch` with `async`/`await` from a public API ([JSONPlaceholder](https://jsonplaceholder.typicode.com)) |

---

## How to run

Every folder is a standalone page. Open its `index.html` in the browser, or use the VS Code **Live Server** extension.

- **lesson-01**, **console-exercices** and **practice/console** print everything to the console (F12 → Console).
- **lesson-03** needs the [CVVJ](https://github.com/felipebsa/CVVJ) API running at `http://localhost:8000`.
- **practice/DOM/04** needs an internet connection to reach JSONPlaceholder.

---

## Related Projects

| Project | Description |
|---------|-------------|
| [CVVJ](https://github.com/felipebsa/CVVJ) | REST API used in lesson-03 as the fetch target, built with FastAPI + SQLAlchemy |

---

## Stack

- [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
- [HTML5](https://developer.mozilla.org/en-US/docs/Web/HTML)
- [CSS3](https://developer.mozilla.org/en-US/docs/Web/CSS)