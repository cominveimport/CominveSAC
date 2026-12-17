# CLAUDE.md

This file provides repository guidance for Claude Code and other coding agents.

## Repository overview

This is a Next.js 16 App Router application deployed to Netlify. The site uses React 19,
JavaScript, CSS, Netlify Edge Functions, Blob Store, and Netlify Image CDN.

## Working directory

- Work only inside this repository unless the task explicitly requires another location.
- Keep changes focused; do not modify unrelated files or discard existing work.
- Prefer existing helpers and patterns over introducing new dependencies.

## Common commands

```bash
npm install
npm run dev
npm run build
npm run lint
```

Use `npm run dev` for local development. Use `npm run build` as the primary build check.
Fix failures caused by the change before reporting completion.

## Project layout

- `app/`: App Router pages, layouts, API route handlers, and feature demos.
- `components/`: Shared React components.
- `netlify/edge-functions/`: Netlify Edge Functions.
- `public/`: Static assets.
- `styles/`: Global styles.
- `utils.js`: Shared utility functions.
- `netlify.toml`: Netlify build and publish configuration.

## Code conventions

- Use JavaScript and ES modules consistently.
- Follow the existing 4-space JSX indentation.
- Use Next.js App Router conventions.
- Use absolute imports from the configured project root when available.
- Preserve server/client component boundaries.
- Keep environment-dependent behavior behind existing Netlify helpers.
- Do not commit secrets, `.env` files, local Netlify state, or generated output.

## Validation

Before finishing a code change:

1. Run the smallest relevant test or lint command.
2. Run `npm run build` for application-level changes.
3. Review `git diff` and remove unintended changes.
4. Confirm the final state is accurate and no secrets were introduced.

## Git rules

Create separate commits per file. Make each commit describe only that file's change.
For example, commit `README.md` separately from a component or configuration file.
