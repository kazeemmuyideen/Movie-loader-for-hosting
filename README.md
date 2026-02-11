# React Movie Loader 🎬

A dynamic, responsive web application built with **React** that allows users to browse popular movies, search for specific titles, and manage a personalized "Favorites" list. This project leverages **The Movie Database (TMDB) API** to provide real-time cinema data.

---

## 🚀 Features

- **Live Movie Data:** Fetches the latest popular movies directly from TMDB.
- **Search Functionality:** Instant filtering of movies through the search bar.
- **Global State Management:** Uses **React Context API** to handle favorite movies across different pages.
- **Persistent Storage:** Saves your favorites to `localStorage` so they remain even after refreshing the browser.
- **Responsive UI:** A grid-based layout that adapts to mobile, tablet, and desktop screens.
- **Interactive Design:** Hover effects, movie overlays, and a dynamic "Favorite" toggle system.

---

## 🛠️ Tech Stack

- **Frontend:** React.js (Hooks, Context API, Router)
- **API:** [The Movie Database (TMDB)](https://www.themoviedb.org/)
- **Styling:** CSS3 (Flexbox & Grid)
- **Icons:** FontAwesome / Unicode Emojis

---

## ⚙️ API Configuration

The app is pre-configured to communicate with the TMDB v3 API.

```javascript
// services/api.js
const API_KEY = "f9ec6fc91a99d304e3c05dfdd057a1f8";
const BASE_URL = "[https://api.themoviedb.org/3](https://api.themoviedb.org/3)";


# File Tree: React

**Generated:** 2/11/2026, 4:40:16 AM
**Root Path:** `c:\Users\pc\Desktop\Teaching\React`

```

└── 📁 frontend
├── 📁 public
│ └── 🖼️ vite.svg
├── 📁 src
│ ├── 📁 assets
│ │ └── 🖼️ react.svg
│ ├── 📁 components
│ │ ├── 📄 MovieCard.jsx
│ │ └── 📄 NavBar.jsx
│ ├── 📁 context
│ │ └── 📄 MovieContext.jsx
│ ├── 📁 css
│ │ ├── 🎨 App.css
│ │ ├── 🎨 Favorites.css
│ │ ├── 🎨 Home.css
│ │ ├── 🎨 MovieCard.css
│ │ ├── 🎨 NavBar.css
│ │ └── 🎨 index.css
│ ├── 📁 pages
│ │ ├── 📄 Favorites.jsx
│ │ └── 📄 Home.jsx
│ ├── 📁 services
│ │ └── 📄 api.js
│ ├── 📄 App.jsx
│ └── 📄 main.jsx
├── ⚙️ .gitignore
├── 📝 README.md
├── 📄 eslint.config.js
├── 🌐 index.html
├── ⚙️ package-lock.json
├── ⚙️ package.json
└── 📄 vite.config.js

```

---


# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
```
