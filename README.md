# Employees App

A small React (Vite) single-page app for managing a list of employees — view, search, filter, add, remove, and toggle employee properties (e.g., "rise" and "increase"). This repository is a lightweight example/demonstration of client-side state handling and component composition in React.

---

## Live demo

If deployed, the app is typically available at:

https://nazarsynchyna.github.io/employees-app/

(Depends on GitHub Pages configuration and whether the `gh-pages` deployment has been run.)

---

## Tech stack & dependencies

- Language: JavaScript
- Framework / build: React (v19) + Vite
- Notable libraries (from package.json):
  - react ^19.2.8
  - react-dom ^19.2.8
  - vite ^8.2.0
  - @vitejs/plugin-react ^6.0.4
  - gh-pages ^6.3.0 (used by the `deploy` script)
- Dev / tooling:
  - eslint and @eslint/js, eslint-plugin-react-hooks, eslint-plugin-react-refresh
  - @types/react, @types/react-dom (present as dev dependencies; project source is JavaScript)

Notes:
- The project uses Vite as the dev server and build tool. `gh-pages` is referenced for deploying the `dist/` folder to GitHub Pages.

---

## Project structure

Below is a concise tree of the repository's important files and folders with short explanations.

```
.
├── index.html                  # Vite HTML entry template
├── package.json                # scripts and dependencies
├── package-lock.json           # lockfile (auto-generated)
├── vite.config.js              # Vite configuration
├── README.md                   # (this file)
└── src/
    ├── main.jsx                # React bootstrap: mounts App and loads global CSS
    ├── index.css               # global styles
    └── components/             # React components used by the app
        ├── app/
        │   ├── App.jsx         # Main App component: state (employees), handlers, layout
        │   └── App.css
        ├── app-info/           # AppInfo component: summary statistics (counts)
        │   ├── app-info.jsx
        │   └── app-info.css
        ├── search-panel/       # Search input component (text search)
        │   ├── search-panel.jsx
        │   └── search-panel.css
        ├── app-filter/         # Filter controls (All, Rise, Salary > threshold)
        ├── employees-list/     # List container that renders list items
        ├── employees-list-item/# Single employee row component (toggle, delete)
        └── employees-add-form/ # Form to add a new employee
```

How it fits together:
- src/main.jsx mounts the App component. App.jsx holds the employees array in React state and implements core behaviors: add, delete, search, filter, toggle properties, and update salary. App passes data and handlers to the child components (AppInfo, SearchPanel, AppFilter, EmployeesList, EmployeesAddForm) which render UI and invoke callbacks.

---

## Features & functionality (verified)

The repository implements the following features, confirmed in the source code (notably src/components/app/App.jsx and associated components):

- Display a list of employees with name, salary, and boolean flags (rise/increase).
- Add new employees via the EmployeesAddForm component.
- Delete employees from the list.
- Search employees by name (real-time filtering via SearchPanel).
- Filter employees using predefined filters (for example: show those with `rise`, or salary above a numeric threshold).
- Toggle employee flags (e.g., `rise`, `increase`) from each list item.
- Edit/update employee salary values via the UI.
- App-level summary statistics (employee counts) displayed in AppInfo.

If you want a mapping of each feature to exact line numbers and prop names, I can list them per component.

---

## Setup & scripts

Prerequisites:
- Node.js (recommend >= 18)
- npm

Install dependencies:

```bash
npm install
```

Run development server (Vite):

```bash
npm run dev
# opens dev server (default at http://localhost:5173)
```

Available npm scripts (from package.json):
- npm run dev     — start Vite dev server
- npm run build   — build production assets (output: dist/)
- npm run preview — preview the production build locally
- npm run lint    — run ESLint over the project
- npm run predeploy — runs `npm run build` (hook used before deploy)
- npm run deploy  — deploy `dist/` to GitHub Pages using `gh-pages -d dist`

Build for production:

```bash
npm run build
```

Preview production build:

```bash
npm run preview
```

Deploy to GitHub Pages (optional):

```bash
npm run deploy
```

Notes:
- The `deploy` script uses `gh-pages` to publish the `dist/` folder. Ensure repository configuration and permissions are set correctly before running.
- package.json does not include a `homepage` field; when deploying to GitHub Pages you may want to add a `homepage` entry or configure gh-pages appropriately.

---

## Recommendations & small fixes to consider

- Add a `homepage` field to package.json if you plan to deploy to GitHub Pages (helps Vite generate correct asset paths), e.g.:

```json
"homepage": "https://nazarsynchyna.github.io/employees-app/"
```

- Consider removing TypeScript type packages (`@types/*`) if you will not migrate to TypeScript, or migrate codebase to TypeScript if those types are desired.
- Run `npm run lint` and resolve any ESLint warnings to maintain code quality.

---

## How to run (quick)

1. Clone the repo
   git clone https://github.com/nazarSynchyna/employees-app.git
2. Install
   npm install
3. Start dev server
   npm run dev
4. Open http://localhost:5173

---

## Author

**Nazar Synchyna** — https://github.com/nazarSynchyna

---

If you want, I can also:
- Add a `homepage` entry to package.json and update any deployment docs.
- Create a more detailed mapping of features to component files and line ranges.
