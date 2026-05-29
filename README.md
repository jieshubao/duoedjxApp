# duoedjxApp

A modern web application built with [Next.js](https://nextjs.org) 16, React 19, TypeScript, and Tailwind CSS v4.

## Tech Stack

- **Framework**: [Next.js](https://nextjs.org) 16 (App Router)
- **Language**: [TypeScript](https://www.typescriptlang.org/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) v4
- **Linting**: [ESLint](https://eslint.org/) with Next.js config
- **Formatting**: [Prettier](https://prettier.io/)

## Prerequisites

- [Node.js](https://nodejs.org/) v20 or later
- [npm](https://www.npmjs.com/) v10 or later

## Getting Started

1. **Install dependencies:**

   ```bash
   npm install
   ```

2. **Run the development server:**

   ```bash
   npm run dev
   ```

3. **Open the app:**

   Navigate to [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

| Command                | Description               |
| ---------------------- | ------------------------- |
| `npm run dev`          | Start development server  |
| `npm run build`        | Build for production      |
| `npm start`            | Start production server   |
| `npm run lint`         | Run ESLint                |
| `npm run format`       | Format code with Prettier |
| `npm run format:check` | Check code formatting     |

## Project Structure

```
src/
├── app/                # Next.js App Router (pages, layouts, styles)
│   ├── globals.css     # Global styles & Tailwind imports
│   ├── layout.tsx      # Root layout
│   └── page.tsx        # Home page
├── components/         # Reusable UI components
└── lib/                # Utility functions & shared logic
public/                 # Static assets (images, fonts, etc.)
```

## Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [TypeScript Documentation](https://www.typescriptlang.org/docs/)
