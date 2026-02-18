Welcome to the development documentation for LiteBI Studio. This page is intended for developers who want to understand the architecture, contribute to the code, or build their own extensions.

## 🏗️ Architecture Overview

LiteBI Studio is a **local-first** web application. Its core philosophy is that the browser is the operating system.

- **No Backend**: There is no traditional server-side component.
- **SQLite WASM**: The entire database runs in a worker thread using WebAssembly.
- **Persistence**: Data is persisted in the browser's **IndexedDB** through the SQLite VFS (Virtual File System).
- **Security**: Authentication (App-PIN) happens entirely on the client side using cryptographic hashes.

## 📂 Project Structure

- `src/`: Main source code.
  - `app/`: React components and views.
    - `components/`: Reusable UI elements (Buttons, Layouts, Widgets).
    - `views/`: Main page components (Dashboard, Settings, About).
  - `core/`: Core logic and infrastructure.
    - `database/`: SQLite wrapper, migration logic, and query execution.
    - `hooks/`: Custom React hooks for global state and DB access.
  - `locales/`: Translation files (JSON) for i18next.
- `public/`: Static assets (Icons, SQLite WASM binaries).
- `docs/`: Documentation and Wiki drafts.

## 🛠️ Development Workflow

### Requirements
- **Node.js** (v18 or higher)
- **npm** or **yarn**

### Scripts
- `npm run dev`: Starts the Vite development server.
- `npm run build`: Compiles the project into the `dist/` folder.
- `npm run compile:schemas`: (Internal) Generates TypeScript types from JSON schemas if applicable.
- `npm run test`: Runs the test suite using Vitest.

## 🧪 Testing

We use **Vitest** and **React Testing Library**.
- Tests are located alongside components or in a dedicated `__tests__` folder.
- Since we use SQLite WASM, some tests might require mocking the database or running in an environment that supports WASM.

## 📝 Contribution Guidelines

1.  **Code Style**: We follow standard Prettier/ESLint rules.
2.  **State Management**: Use React Hooks and Context for local state. Large datasets should stay in the SQLite database, not in React state.
3.  **UI/UX**: We use **Tailwind CSS** for styling. Keep the design consistent with the existing "LiteBI" aesthetic (modern, blue-indigo gradients, glassmorphism).
4.  **Localization**: Never hardcode text. Always use `t()` from `react-i18next` and update `locales/de.json` and `locales/en.json`.

## 🚀 Future Roadmap
- [ ] Plugin System (Ability to add custom widget types).
- [ ] Enhanced Visualization Engine (More chart types).
- [ ] Direct SQL Export.
- [ ] Collaborative mode (Peer-to-peer syncing).

---

*Questions? Feel free to open a [Discussion](https://github.com/hrmnns/litebistudio/discussions) on GitHub.*
