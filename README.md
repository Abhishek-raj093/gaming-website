# 🎮 Gaming Website

<p align="center">
<img src="public/Hero.png" alt="Gaming website hero page screenshot" />
</p>

<div align="center">

  <img src="https://img.shields.io/badge/-Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/-React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/-Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/-CSS-1572B6?style=for-the-badge&logo=css&logoColor=white" alt="CSS" />
  <img src="https://img.shields.io/badge/-ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white" alt="ESLint" />

</div>

---

## 📖 Overview

> **Gaming Website** is a modern, responsive gaming discovery landing page featuring a promotional hero, popular game cards, gaming news, recommended articles, and a newsletter panel.

Built with **React 18**, **Vite 8**, and **Tailwind CSS 3**, the application provides a polished gaming experience entirely on the client. It uses local artwork and reusable React components without requiring a backend, authentication provider, or external API.

### 🔍 What You Can Do

| Feature | Details |
| :--- | :--- |
| **Discover Games** | Explore a large hero banner and enter the gaming discovery page |
| **Browse Trending Games** | View six popular game cards with cover artwork and follower counts |
| **Read Featured Articles** | Browse recommended gaming articles in a desktop article grid |
| **Catch Up on News** | Review recent releases and news cards in the What's New section |
| **Explore Platform News** | View Android, Apple, and other platform indicators |
| **Use It on Any Screen** | Browse a responsive layout optimized for desktop and mobile devices |

### 🧭 How It Works

<table>
  <tr>
    <td width="33%" align="center">
      <h3>🎮 1. Discover</h3>
      <p>Enter the page and view the headline, promotional artwork, and hero call-to-action.</p>
    </td>
    <td width="33%" align="center">
      <h3>🕹️ 2. Explore</h3>
      <p>Browse trending game cards and featured articles from the same dark gaming interface.</p>
    </td>
    <td width="33%" align="center">
      <h3>📰 3. Stay Updated</h3>
      <p>Review the latest news and explore the newsletter signup panel.</p>
    </td>
  </tr>
</table>

> ⚡ **Built for a smooth experience** — React renders modular page sections, Tailwind CSS creates the responsive layout, and React Icons supplies the interface graphics.

## ✨ Features

- 📱 Responsive navigation and page sections
- 🔍 Search field for discovering games
- 🔐 Login and sign-up interface controls
- 🖼️ Full-width gaming hero with character artwork
- 🔥 Trending games with cover images and follower counts
- 📰 Recommended article cards and featured news panels
- 🆕 What's New section with platform indicators
- 💌 Newsletter subscription form
- 🎨 Tailwind CSS gradients, spacing, typography, breakpoints, and shadows
- 🖥️ Local game, logo, and character assets
- 🧩 Reusable React components for every major page section
- 🌙 Consistent dark-blue gaming visual theme

## 🛠️ Tech Stack

- ⚛️ React 18
- ⚡ Vite
- 🎨 Tailwind CSS 3
- 🧰 PostCSS
- 🎯 React Icons
- 🧹 ESLint
- 🟨 JavaScript and JSX

## 🚀 Getting Started

### 📋 Prerequisites

- Node.js 18 or newer
- npm
- A modern browser such as Chrome, Edge, Firefox, or Safari
- Visual Studio Code or another code editor

Check the installed versions:

```bash
node --version
npm --version
```

### 📂 Open the Project

```bash
cd D:\gaming-website
```

The project can also be opened directly through Visual Studio Code.

### 📦 Install Dependencies

Install the exact dependency versions in `package-lock.json`:

```bash
npm ci
```

Use `npm install` instead when adding or updating packages:

```bash
npm install
```

### ▶️ Run the Development Server

```bash
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`.

Vite automatically reloads the page whenever source files change. Press `Ctrl+C` to stop the server.

To use another port:

```bash
npm run dev -- --port 3000
```

### 🏗️ Build for Production

```bash
npm run build
```

The production files are generated in the `dist` directory.

### 👀 Preview the Production Build

```bash
npm run preview
```

### 🧹 Run Lint Checks

```bash
npm run lint
```

## 🖥️ Local Preview

After starting the development server, open `http://localhost:5173` in a browser. Confirm that the navigation, hero artwork, trending cards, article grid, What's New cards, newsletter panel, and footer all render correctly.

Before finishing changes, run:

```bash
npm run lint
npm run build
```

## 🔗 Available Sections

| Section | Component | Description |
| :--- | :--- | :--- |
| `Navigation` | `Navbar.jsx` | Logo, Explore, Release, search, Login, and Sign Up controls |
| `Hero` | `Hero.jsx` | Gaming headline, cover background, character artwork, and CTA |
| `Trending Games` | `TrendingGames.jsx` | Six game cards with follower counts |
| `Recommended Articles` | `RecommendedArticles.jsx` | Featured and secondary gaming articles |
| `What's New` | `WhatsNew.jsx` | News cards and newsletter subscription panel |
| `Footer` | `Footer.jsx` | Closing message and project credit |

## 🎨 Customization

- Update theme colors and container settings in `tailwind.config.js`.
- Configure CSS processing in `postcss.config.js`.
- Replace game artwork in `src/assets/game/`.
- Replace character artwork in `src/assets/characters/`.
- Replace hero artwork in `src/assets/hero/`.
- Update the logo in `src/assets/logo.png`.
- Edit page sections in `src/components/`.
- Change the component composition in `src/App.jsx`.
- Change the browser title and favicon in `index.html`.

## 🌐 Browser Support

- 🌐 Google Chrome
- 🔷 Microsoft Edge
- 🦊 Mozilla Firefox
- 🧭 Safari
- ⚙️ Other modern browsers with ES module support

## 🔍 Troubleshooting

> 💡 **Quick tip:** Check the terminal and browser console first. Most setup issues are related to dependencies, ports, asset paths, or lint/build diagnostics.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📦 Dependencies Cannot Be Installed</h3>
      <p><strong>Symptoms:</strong> npm reports missing packages or exits with installation errors.</p>
      <p><strong>Try this:</strong></p>
      <p>Confirm that Node.js and npm are installed, open the terminal inside the project folder, and reinstall the dependencies using the package lock file.</p>
      <p>Also remove an interrupted <code>node_modules</code> folder before retrying.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🚪 Port 5173 Is Already in Use</h3>
      <p><strong>Symptoms:</strong> Vite cannot start on the default local address.</p>
      <p><strong>Try this:</strong></p>
      <p>Start the development server with port 3000 instead. Open <code>http://localhost:3000</code>, or use the alternate URL printed in the terminal.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🖼️ Images Do Not Load</h3>
      <p><strong>Symptoms:</strong> Blank image areas or broken asset icons appear in the page.</p>
      <p><strong>Check these items:</strong></p>
      <ul>
        <li>Imported asset paths match files in <code>src/assets/</code>.</li>
        <li>File and directory capitalization is exact.</li>
        <li>Vite is restarted after moving or renaming assets.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🧹 Build or Lint Errors</h3>
      <p><strong>Symptoms:</strong> Validation or production output reports a failure.</p>
      <p><strong>Run the checks separately:</strong></p>
      <p>Run the lint check, then run the production build. Use the reported file and line number to fix the exact issue, then repeat both checks.</p>
    </td>
  </tr>
</table>

### ✅ Setup Health Checklist

| Check | Expected Result |
| :--- | :--- |
| 🟢 Node.js | Installed and available in the terminal |
| 🟢 npm | Installed with Node.js |
| 🟢 Dependencies | `node_modules/` is created successfully |
| 🟢 Development Server | Vite prints a local URL |
| 🟢 Browser Page | Logo, hero, cards, and footer are visible |
| 🟢 Validation | Lint and build commands finish successfully |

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
│   │   ├── hero/
│   │   └── logo.png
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
├── index.html
├── package.json
├── package-lock.json
├── tailwind.config.js
├── postcss.config.js
├── vite.config.js
└── README.md
```

## 🗺️ Roadmap

| Status | Planned Enhancement |
| :---: | :--- |
| 🟢 | Connect navigation links to real page destinations |
| 🟢 | Replace placeholder game and article copy with production content |
| 🟡 | Implement working game search and filtering |
| 🟡 | Connect login and sign-up actions to authentication |
| 🟡 | Store newsletter submissions through a backend service |
| 🔵 | Fetch games and articles from an API or CMS |
| 🔵 | Add automated component and end-to-end tests |

<div align="center">

**🟢 Ready to build • 🟡 In exploration • 🔵 Planned for the future**

</div>

## 📝 Development Notes

> A lightweight, component-driven landing page built to stay simple, responsive, and easy to extend.

| Area | Implementation |
| :--- | :--- |
| 🎮 **Content** | Game cards and news content live in React component data arrays |
| 🎨 **Design System** | Tailwind CSS defines layouts, gradients, breakpoints, and typography |
| 🖼️ **Assets** | Images and character artwork are stored locally |
| 📱 **Responsive Layout** | Tailwind breakpoints reorganize content across screen sizes |
| 🧩 **Architecture** | Major page areas are separated into reusable components |
| 🔌 **Integration** | The current page is fully front-end with no backend or external API |

<div align="center">

**Fast ⚡ • Modular 🧩 • Responsive 📱 • Easy to customize 🎨**

</div>
