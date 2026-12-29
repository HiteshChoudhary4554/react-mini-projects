# ReactJS Projects

A collection of small React projects built while learning React step by step, from the basics to routing and the Context API.

## Projects

| Folder | What it does | Concepts |
|---|---|---|
| `customReact` | A tiny custom `render` function in plain JavaScript | How React creates DOM elements |
| `vite-project` | First Vite app, experimenting with elements | JSX, `React.createElement`, components |
| `01basicreact` | Starter app made with Create React App | Project structure |
| `02Counter` | Counter with add and remove buttons | `useState` |
| `03tailwindProps` | Reusable card component | Props, default values, Tailwind CSS |
| `04BgChanger` | Change the background color with buttons | State, event handling |
| `05passwordGenerator` | Random password generator with length, number and symbol options, plus copy | `useCallback`, `useEffect`, `useRef` |
| `06CurrencyConvertor` | Currency converter UI using the Frankfurter API | Custom hooks, `useId`, API calls |
| `07reactRouter` | Multi-page website | React Router, nested routes, URL params, loaders |
| `08miniContext` | Mini login and profile demo | Context API, `useContext` |

## Tech Stack

- React 19
- Vite 7 (`01basicreact` uses Create React App)
- Tailwind CSS 4
- React Router 7

## Getting Started

### Requirements

- Node.js 20.19+ or 22.12+
- npm

### Run a project

Each folder is a separate app with its own dependencies.

```bash
git clone https://github.com/HiteshChoudhary4554/ReactJS-Projects.git
cd ReactJS-Projects/02Counter   # choose any project
npm install
npm run dev
```

Open the URL shown in the terminal (usually `http://localhost:5173`).

For `01basicreact`, use `npm start` instead of `npm run dev`.

For `customReact`, open `index.html` in your browser. No installation is needed.

## Known Issues

- `06CurrencyConvertor`: the target currency rate is hardcoded to `85.2`, so conversions are not accurate yet.
- `07reactRouter`: `main.jsx` imports `./layout.jsx`, but the file is `Layout.jsx`. This fails on case-sensitive systems such as Linux.
- `05passwordGenerator`: the random index is off by one, and `Math.random()` is not suitable for real passwords.

## Notes: Adding Bootstrap to a Vite Project

```bash
npm install bootstrap
```

```js
import 'bootstrap/dist/css/bootstrap.min.css'
// Optional: needed for dropdowns, modals, etc.
import 'bootstrap/dist/js/bootstrap.bundle.min.js'
```

## Author

[HiteshChoudhary4554](https://github.com/HiteshChoudhary4554)
