# Chinmay Raut · Portfolio

[Portfolio website](https://thexplorer01.github.io/portfolio/) · [GitHub profile](https://github.com/thexplorer01)

A single-page React and TypeScript site for my coursework, projects and learning notes. The Projects section links directly to three data repositories. A separate GitHub request shows up to six recently updated repositories. The direct links stay available even when that request fails.

## Run locally

Use Node.js 22.12+ and pnpm 10.4.1, the package manager pinned in [package.json](package.json).

```bash
pnpm install --frozen-lockfile
pnpm run dev
```

Open the URL printed by Vite under `/portfolio/`. The public repository feed needs internet access and uses no GitHub token. The contact form opens the visitor's email client.

## Where to edit

- [Home.tsx](client/src/pages/Home.tsx) contains the sections, links and GitHub feed.
- [index.css](client/src/index.css) controls styling and responsive layout.
- [vite.config.ts](vite.config.ts) sets the Pages base path and writes the client build to `dist/`.

## Check before publishing

```bash
pnpm run check
pnpm run build
pnpm run preview
```

Check mobile navigation, the three project links and the contact action. Block the GitHub request once to confirm the static links still work.

Use Vite preview for the built site. The separate Express entry expects `dist/public`, while Vite writes to `dist`. The deployment script publishes to `gh-pages` and is separate from local preview.
