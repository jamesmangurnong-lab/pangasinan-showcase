# Pangasinan Heritage Digital

**Student Name:** James Carl Mangurnong

**Selected Framework:** React (Vite)

**Live Website:** https://jamesmangurnong-lab.github.io/pangasinan-showcase/

---

## About

A React web application showcasing heritage sites across Pangasinan,
including the Hundred Islands, Bolinao Lighthouse, and more. It is built
using Brad Frost's Atomic Design methodology (atoms, molecules, and
organisms).

## Features

- Responsive navbar with a mobile dropdown menu
- Live search filtering by site name or location
- "Load More" button to reveal additional heritage sites
- About and Contact sections

## Getting Started

In the project directory, you can run:

### `npm install`

Installs all project dependencies. Run this first after cloning.

### `npm run dev`

Runs the app in development mode.\
Open [http://localhost:5173](http://localhost:5173) to view it in your browser.

### `npm run build`

Builds the app for production to the `dist` folder, ready for static
deployment.

### `npm run preview`

Serves the production build locally so you can check it before deploying.

### `npm run deploy`

Builds the app and publishes the `dist` folder to GitHub Pages.

## Project Structure (Atomic Design)

```
src/
├── components/
│   ├── atoms/        # Smallest UI pieces (Button, Input, Logo)
│   ├── molecules/    # Atoms combined (SearchBar, SiteCard)
│   └── organisms/    # Larger sections (Navbar, SiteGrid, Footer)
├── App.jsx
└── main.jsx
```