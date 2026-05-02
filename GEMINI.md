# GEMINI.md - Project Instructions

This file provides architectural context and development guidelines for the **Chrome Extension (MV3) Boilerplate with React 18 and Webpack 5**.

## Project Overview

A modern boilerplate for building Chrome Extensions using:
- **Manifest V3**: The latest version of the Chrome Extensions platform.
- **React 18**: For building UI components in popups, options, and new tab pages.
- **Webpack 5 & Webpack Dev Server 5**: For bundling, hot reloading, and efficient development.
- **TypeScript & JSX**: Support for both TypeScript (`.tsx`) and JavaScript (`.jsx`).
- **SASS/SCSS**: Built-in support for styling.

### Architecture

The project is organized around extension entry points defined in `src/pages/`:
- **Background**: Service worker for background tasks (`src/pages/Background/`).
- **Content**: Scripts injected into web pages (`src/pages/Content/`).
- **Popup**: The UI that appears when clicking the extension icon (`src/pages/Popup/`).
- **Options**: The extension's settings page (`src/pages/Options/`).
- **Newtab**: Replaces the default Chrome new tab page (`src/pages/Newtab/`).
- **Devtools/Panel**: Custom tools for Chrome Developer Tools (`src/pages/Devtools/` and `src/pages/Panel/`).

The `webpack.config.js` dynamically generates the corresponding HTML files and bundles for each entry point. The `src/manifest.json` is automatically updated with version and description from `package.json` during the build process.

## Building and Running

### Commands

- **Install dependencies**:
  ```bash
  npm install
  ```

- **Development mode** (with auto-reload):
  ```bash
  npm start
  ```
  *Note: To run on a different port:* `PORT=6002 npm start`

- **Production build**:
  ```bash
  npm run build
  ```
  *Output is generated in the `build/` directory.*

- **Format code**:
  ```bash
  npm run prettier
  ```

### Loading in Chrome

1. Go to `chrome://extensions/`.
2. Enable **Developer mode**.
3. Click **Load unpacked**.
4. Select the `build/` folder in this project's root.

## Development Conventions

- **Entry Points**: Always place new entry points in `src/pages/` and register them in `webpack.config.js` if they are not already listed.
- **TypeScript**: Prefer `.tsx` for new UI components and `.ts` for utility logic.
- **Manifest Updates**: Modify `src/manifest.json` for permissions and basic structure, but remember that `version` and `description` are pulled from `package.json`.
- **Content Scripts CSS**: Content scripts should list their CSS in `src/manifest.json`.
- **Secrets**: Use `secrets.development.js` or `secrets.production.js` in the root for sensitive keys. These are automatically aliased to `secrets` in the code and ignored by Git.
- **Styling**: Prefer SASS (`.scss`) or CSS Modules if configured. Standard CSS is also supported.
- **Image Assets**: Place images in `src/assets/img/`. Icons are automatically copied to the `build/` folder if referenced in `webpack.config.js`.

## Key Files

- `package.json`: Project metadata and dependencies.
- `webpack.config.js`: Main build configuration.
- `src/manifest.json`: Extension configuration (MV3).
- `utils/webserver.js`: Custom script for the development server.
- `MANUAL.md`: User-facing guide for the boilerplate.
