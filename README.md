# CV Lit

CV Lit is a personal CV website built with Lit, TypeScript, Eleventy, Nunjucks,
and Vite. The CV content is kept in YAML, rendered into a static HTML entry
point, and enhanced with reusable Lit web components.

## Prerequisites

- Node.js 22 or newer (the repository pins Node.js 24 in `.nvmrc`)
- npm

If you use nvm, activate the repository's Node.js version with:

```sh
nvm use
```

## Installation

```sh
npm ci
```

## Development

Start the Vite development server:

```sh
npm run dev
```

Vite serves the application at `http://localhost:3000/`.

The CV content is stored in `data/cv.yml`. Eleventy and Nunjucks use
`templates/index.html` to generate `src/index.html`. After changing
`data/cv.yml`, run:

```sh
npm run generate
```

`npm run dev` does not watch `data/cv.yml`, so `npm run generate` must be run
again whenever the YAML content changes.

## Available npm commands

| Command | Description |
| --- | --- |
| `npm run generate` | Render `data/cv.yml` through the Nunjucks template into `src/index.html`, then format the generated file. |
| `npm run dev` | Start the Vite development server on port 3000. |
| `npm run build` | Generate `src/index.html`, then create the production build in `dist/`. |
| `npm run preview` | Serve the production build locally with Vite preview. |
| `npm run lint` | Run the Lit analyzer and ESLint. |
| `npm run lint:lit-analyzer` | Run only the Lit analyzer. |
| `npm run lint:eslint` | Run only ESLint. |
| `npm run format` | Format the repository with Prettier. |
| `npm test` | Install the Chromium Playwright browser and run the Playwright tests. |

## Generation workflow

1. Edit the CV content in `data/cv.yml`.
2. Eleventy loads YAML data and processes `templates/index.html` as a Nunjucks
   template.
3. `npm run generate` writes the result to `src/index.html` and formats it.
4. Vite builds and serves `src/index.html`, `src/index.ts`, styles, images, and
   the Lit components in `src/components/`.

The Lit components provide the reusable page elements; their content is supplied
by the generated HTML and YAML-driven sections.

## Linting

```sh
npm run lint
```

To run the two lint checks separately:

```sh
npm run lint:lit-analyzer
npm run lint:eslint
```

## Tests

The Playwright test opens `http://localhost:4173/`, so start a production preview
before running the tests:

```sh
npm run build
npm run preview
```

In another terminal, run:

```sh
npm test
```

The test command installs Chromium if needed and runs tests in `tests/`.

## Production build

Create a production build with:

```sh
npm run build
```

This regenerates `src/index.html` and writes the built application to `dist/`.
To inspect the production build locally:

```sh
npm run preview
```
