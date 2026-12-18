# Gaming Website

A responsive gaming discovery landing page built with React, Vite, and Tailwind CSS. The interface includes a hero section, trending games, recommended articles, latest news, newsletter signup, navigation, and footer.

![Gaming Website preview](./public/Hero.png)

## Features

- Responsive navigation with search, login, and sign-up controls
- Promotional hero banner with a game-character artwork
- Trending games card section with follower counts
- Recommended articles and news cards
- "What's New" section with platform icons
- Newsletter subscription form
- Tailwind CSS utility-based styling
- Built with reusable React components

## Tech Stack

- React 18
- Vite
- Tailwind CSS
- PostCSS
- Autoprefixer
- React Icons
- JavaScript and JSX

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm

### Installation

```bash
npm install
```

### Run Locally

```bash
npm run dev
```

Open the local URL shown in the terminal, usually `http://localhost:5173`.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Project Structure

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

## Customization

- Update colors and Tailwind settings in `tailwind.config.js`, if added.
- Replace images in `src/assets/` or `public/`.
- Edit page sections in `src/components/`.
- Update the app composition in `src/App.jsx`.

## Production Build

```bash
npm run build
npm run preview
```
