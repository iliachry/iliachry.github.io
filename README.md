# iliachry.github.io — Personal GitHub Pages & Portfolio

Personal website and GitHub Pages root for Ilias Chrysovergis — researcher, software architect, and founder (`https://iliachry.com`).

## Tech Stack

- **Framework**: Next.js 15 (App Router, static export via `next.config.ts`)
- **Language**: TypeScript
- **Styling**: Tailwind CSS v4 (`src/app/globals.css`)
- **Deployment**: GitHub Pages (`.github/workflows/deploy.yml`)

## Project Structure

```
src/
├── app/
│   ├── globals.css
│   ├── icon.svg
│   ├── layout.tsx
│   ├── not-found.tsx
│   └── page.tsx
└── components/
    ├── theme-provider.tsx
    └── ui/
        └── cyberpunk-terminal.tsx
```

## Development

```bash
npm install
npm run dev
npm run build
```
