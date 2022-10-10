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

***

## Setup

### Installing Vue
```sh
npm init vue@latest
```

![image](https://user-images.githubusercontent.com/11268952/194932373-9619f318-d1cc-4097-8c78-0df89a1aaef6.png)

Optionally remove `.vscode` directory.
```sh
rm -rf .vscode
```

Install packages, lint and run dev

```sh
cd domkrag
npm install
npm run lint
npm run dev
```

![image](https://user-images.githubusercontent.com/11268952/194932526-f4087864-6eed-4dcb-9295-bfb8a4a4cd2a.png)

This will give us a stock standard Vue app which can be opened in a browser using the URL presented. 

![image](https://user-images.githubusercontent.com/11268952/194932677-5c25c80b-b047-4e9f-b89d-1721f6b93017.png)