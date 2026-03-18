# Vite + Express + React Boilerplate

A modern, fast, and clean boilerplate for building full-stack web applications. It uses Vite for lightning-fast frontend tooling, React for the UI, Express for the backend API, and Tailwind CSS & Shadcn UI for styling.

## 🚀 Tech Stack

- **Frontend**: React 19, Vite, Tailwind CSS v4, Shadcn UI, TypeScript
- **Backend**: Express, Node.js, TypeScript, Vite-Express
- **Tooling**: ESLint, Prettier, Nodemon, TSX

## 📂 Project Structure

```
.
├── src/
│   ├── client/       # React frontend code (components, hooks, lib, App.tsx)
│   └── server/       # Express backend code (API routes, controllers, main.ts)
├── public/           # Static assets
├── index.html        # Vite entry HTML
├── vite.config.ts    # Vite configuration
└── package.json      # Shared dependencies and scripts
```

## 🛠️ Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- npm, yarn, pnpm, or bun

### Installation

1. Clone the repository and install dependencies:

```bash
npm install
```

### Development

Start the development server. This will run both the Express backend and the Vite frontend concurrently with hot-module replacement (HMR).

```bash
npm run dev
```

The app will be running at [http://localhost:3000](http://localhost:3000).

### Building for Production

To build the project for production:

```bash
npm run build
```

This will compile the TypeScript code and bundle the Vite frontend into the `dist` directory.

### Starting in Production

After building, you can start the production server:

```bash
npm run start
```

## ✨ Features

- **Unified Codebase**: Both frontend and backend share the same `package.json` and TypeScript configuration, making dependency management much simpler.
- **Vite-Express**: Seamlessly serves Vite during development and serves the built static files during production without any complex configuration.
- **Shadcn UI Setup**: Pre-configured with Shadcn UI and Radix UI primitives. You can add new components easily via the CLI (e.g., `npx shadcn@latest add button`).
- **Tailwind v4**: Out-of-the-box support for the latest Tailwind CSS Vite plugin.

## 📜 License

MIT License. Do whatever you want with it!
