<img src=".github/eglador-logo.svg" alt="eglador-ui-react-file-manager" width="200" />

# eglador-ui-react-file-manager

[![npm version](https://img.shields.io/npm/v/eglador-ui-react-file-manager?style=flat-square&color=blue)](https://www.npmjs.com/package/eglador-ui-react-file-manager)
[![npm downloads](https://img.shields.io/npm/dm/eglador-ui-react-file-manager?style=flat-square&color=green)](https://www.npmjs.com/package/eglador-ui-react-file-manager)
[![license](https://img.shields.io/npm/l/eglador-ui-react-file-manager?style=flat-square)](https://github.com/eglador/eglador-ui-react-file-manager/blob/main/LICENSE)
![tailwind v4](https://img.shields.io/badge/tailwindcss-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![react >= 19](https://img.shields.io/badge/react-%3E%3D19-61DAFB?style=flat-square&logo=react&logoColor=white)
![typescript](https://img.shields.io/badge/typescript-ready-3178C6?style=flat-square&logo=typescript&logoColor=white)

A modern, headless, compound-component file manager for React — styled with **Tailwind CSS v4**.

## Installation

```bash
npm install eglador-ui-react-file-manager
```

**Peer dependencies:** `react ^19` · `react-dom ^19` · `tailwindcss ^4`

## Setup

Add the following to your global stylesheet so Tailwind picks up the component classes:

```css
@import "tailwindcss";
@source "../node_modules/eglador-ui-react-file-manager";
```

The `@source` path is relative to the CSS file location:

| Framework | CSS file location | Path |
|---|---|---|
| Next.js (App Router) | `app/globals.css` | `../node_modules/eglador-ui-react-file-manager` |
| Next.js (`src/`) | `src/app/globals.css` | `../../node_modules/eglador-ui-react-file-manager` |
| Vite | `src/index.css` | `../node_modules/eglador-ui-react-file-manager` |

## Development

```bash
npm install
npm run dev               # tsup watch mode
npm run build             # production build to dist/
npm run typecheck         # tsc --noEmit
npm run storybook         # Storybook dev (http://localhost:6006)
npm run build-storybook   # static Storybook export
```

## Publishing

Publishing is automated via GitHub Actions. When a GitHub Release is created, the package is published to npm.

1. Update `version` in `package.json`
2. Commit and push
3. Create a GitHub Release with a matching tag (e.g. `v1.0.0`)

## Author

Kenan Gündoğan — [https://github.com/kenangundogan](https://github.com/kenangundogan)

Maintained under [Eglador](https://github.com/eglador)

## License

MIT
