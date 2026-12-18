# 🎮 Gaming Website

## 📋 Summary

Gaming Website is a responsive, frontend-only gaming discovery and news landing page built with React, Vite, Tailwind CSS, and React Icons. It presents a polished dark-blue gaming interface designed around browsing popular games, discovering featured articles, and catching up on recent releases.

The page is composed of modular React components that each own a clear section of the experience: a branded navigation bar, promotional hero, trending game cards, a desktop-focused recommended articles grid, a latest-news and newsletter area, and a footer. Game covers and character artwork are stored locally, so the main visual experience works without external image services.

The project is primarily a static UI implementation. Navigation links, search, account buttons, article controls, and the newsletter form are intentionally visual at this stage and can be connected to routes, authentication, a search service, or a form backend in a future iteration.

![Gaming Website preview](./public/Hero.png)

## 🧩 Page Overview

| Section | Component | Purpose |
| --- | --- | --- |
| Navigation | `Navbar` | Displays the logo, Explore and Release links, game search field, Login, and Sign Up actions |
| Hero | `Hero` | Uses a full-width cover image and character artwork to promote game discovery |
| Trending Games | `TrendingGames` | Shows six game cards with cover images, titles, and follower counts |
| Recommended Articles | `RecommendedArticles` | Presents a larger featured article alongside two smaller article panels on desktop |
| What's New | `WhatsNew` | Lists recent game news cards with platform indicators and a newsletter panel |
| Footer | `Footer` | Shows the closing call-to-action and project credit |

## ✨ What the Interface Demonstrates

- Responsive layout changes across mobile and desktop breakpoints
- Component-based JSX structure with data-driven game cards
- Tailwind utility classes for spacing, typography, gradients, overlays, grids, and responsiveness
- Reusable assets from the local `src/assets` directory
- Inline React style objects for dynamic background images
- Icon usage through `react-icons`
- Static newsletter, search, login, sign-up, and "View All" UI patterns

## 🚀 Features

- Responsive navigation with search, login, and sign-up controls
- Promotional hero banner with a game-character artwork
- Trending games card section with follower counts
- Recommended articles and news cards
- "What's New" section with platform icons
- Newsletter subscription form
- Tailwind CSS utility-based styling
- Built with reusable React components

## 🛠️ Tech Stack

- React 18
- Vite
- Tailwind CSS
- PostCSS
- Autoprefixer
- React Icons
- JavaScript and JSX

## ▶️ Getting Started

### 📦 Prerequisites

- Node.js 20.19 or newer (recommended for the installed Vite version)
- npm, included with Node.js
- A modern browser such as Chrome, Edge, or Firefox
- A terminal: PowerShell, Command Prompt, or Visual Studio Code's integrated terminal

Check that Node.js and npm are available:

```bash
node --version
npm --version
```

### 📂 Open the Project

From the project folder:

```bash
cd D:\gaming-website
```

If the project is opened in Visual Studio Code, the integrated terminal should open directly in the project directory.

### 🔧 Installation

Install the exact dependency versions recorded in `package-lock.json`:

```bash
npm ci
```

Use `npm install` instead when adding or updating dependencies:

```bash
npm install
```

### 🌐 Run Locally

Start the Vite development server:

```bash
npm run dev
```

Vite will print a local address in the terminal. Open that address in a browser, usually:

```text
http://localhost:5173
```

The development server supports hot module replacement, so saved source changes appear in the browser automatically. Press `Ctrl+C` in the terminal to stop the server.

If port `5173` is already in use, Vite will choose the next available port or accept an alternate port:

```bash
npm run dev -- --port 3000
```

### ✅ Verify the Development Setup

After opening the page, confirm that:

- The navbar and logo are visible
- The hero banner and character artwork load
- The trending game cards are rendered
- Recommended articles and the latest-news section display correctly
- The footer appears at the bottom of the page
- Browser developer tools show no missing asset or JavaScript errors

## 📜 Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## 📁 Project Structure

```text
gaming-website/
├── public/
│   ├── Hero.png
│   ├── favicon.png
│   └── favicon.ico
├── src/
│   ├── assets/
│   │   ├── characters/
│   │   ├── game/
│   │   └── hero/
│   ├── components/
│   │   ├── Footer/
│   │   ├── Hero/
│   │   ├── Navbar/
│   │   ├── RecommendedArticles/
│   │   ├── TrendingGames/
│   │   └── WhatsNew/
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── package.json
├── vite.config.js
└── README.md
```

## 🎨 Customization

- Update colors and Tailwind settings in `tailwind.config.js`, if added.
- Replace images in `src/assets/` or `public/`.
- Edit page sections in `src/components/`.
- Update the app composition in `src/App.jsx`.

## 🏗️ Production Build

```bash
npm run build
npm run preview
```
