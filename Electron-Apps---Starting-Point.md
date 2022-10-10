# Electron Apps - Starting Point

A quick guide for setting up a very basic [Electron App](https://www.electronjs.org/) running [Vue 3](https://vuejs.org/), [Vite](https://vitejs.dev/), and [Tailwind](https://tailwindcss.com/).


## Notes on VueJS
- VueJS will be the base of  the package.
- Using Vite as development environment and build tool.
- Making use of [vite-plugin-electron](<https://github.com/electron-vite/vite-plugin-electron/tree/main/packages/electron>) to integrate Electron and Vite:
  `npm run dev` will start the dev server and start the Electron App loading the Vite dev server URL into the browser window.

## Notes on Electron
- Using [Electron Forge](https://www.electronforge.io/) for creating, publishing, and installing Electron applications.

## Notes on Structure
Different parts of the app will live in a packages directory to follow the inner workings of an Electron app.
- `packages/main` - Main Electron process
- `packages/preload` - Exposing arbitrary APIs in the `window` through inter-process communication (IPC)
- `packages/renderer` - The VueJS application that will be loaded in the window.