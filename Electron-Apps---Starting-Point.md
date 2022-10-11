A quick guide for setting up a very basic [Electron App](https://www.electronjs.org/) running [Vue 3](https://vuejs.org/), [Vite](https://vitejs.dev/), and [Tailwind](https://tailwindcss.com/).


# Notes on VueJS
- VueJS will be the base of  the package.
- Using Vite as development environment and build tool.
- Making use of [vite-plugin-electron](<https://github.com/electron-vite/vite-plugin-electron/tree/main/packages/electron>) to integrate Electron and Vite:
  `npm run dev` will start the dev server and start the Electron App loading the Vite dev server URL into the browser window.

# Notes on Electron
- Using [Electron Forge](https://www.electronforge.io/) for creating, publishing, and installing Electron applications.

# Notes on Structure
Different parts of the app will live in a packages directory to follow the inner workings of an Electron app.
- `packages/main` - Main Electron process
- `packages/preload` - Exposing arbitrary APIs in the `window` through inter-process communication (IPC)
- `packages/renderer` - The VueJS application that will be loaded in the window.

***

# Installation and Setup

## VueJS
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


**Move Vue into `packages/renderer`**

Best to do this from command line

```sh
mkdir -p packages/renderer
mv public/ src/ index.html vite.config.js packages/renderer
```
![image](https://user-images.githubusercontent.com/11268952/194933473-00470e85-d1b4-4fef-b0ce-0a02f1f0ae7b.png)

Update the VueJS project root and specify vite config in `packages.json`


```yaml
# ...
"scripts": {  
  "dev": "vite packages/renderer/ --config packages/renderer/vite.config.js",  
  "build": "vite build packages/renderer/ --config packages/renderer/vite.config.js --outDir ../../dist --emptyOutDir",  
  # ...
},
# ...
```

![image](https://user-images.githubusercontent.com/11268952/194938695-349339ca-583c-43ff-a3b3-7befa6b1a155.png)

## Electron
Install the electron packages as well as the vite plugin

```sh
npm install --save-dev electron
npm install --save-dev vite-plugin-electron
```

![image](https://user-images.githubusercontent.com/11268952/194939142-78e42b7d-f198-4400-91b2-a9c866f0e38e.png)

Before continuing further add Node.js global variables and Node.js scoping to `.eslintrc.cjs`

```javascript
/* eslint-env node */  
require("@rushstack/eslint-patch/modern-module-resolution");  
  
module.exports = {  
  root: true,  
  env: {  
    node: true,  
  },  
  extends: [  
    "plugin:vue/vue3-essential",  
    "eslint:recommended",  
    "@vue/eslint-config-prettier",  
  ],  
  parserOptions: {  
    ecmaVersion: "latest",  
  },  
};
```

![image](https://user-images.githubusercontent.com/11268952/194939285-16a0e287-58da-4541-a0f0-f6502c182aa1.png)

Create the simplest electron `main.js` file in `packages/main/`

```javascript
const { app, BrowserWindow } = require("electron");  
  
const createWindow = () => {  
  const win = new BrowserWindow({  
    width: 800,  
    height: 600,  
  });  
  
  if (process.env.VITE_DEV_SERVER_URL) {  
    win.loadURL(process.env.VITE_DEV_SERVER_URL);  
    win.webContents.openDevTools();  
  } else {  
    win.loadFile("./dist/index.html");  
  }  
};  
  
app.whenReady().then(() => {  
  createWindow();  
  
  // Open a window if none are open (macOS)  
  app.on("activate", () => {  
    if (BrowserWindow.getAllWindows().length === 0) {  
      createWindow();  
    }  
  });  
});  
  
// Quit the app when all windows are closed (Windows & Linux)  
app.on("window-all-closed", () => {  
  if (process.platform !== "darwin") {  
    app.quit();  
  }  
});
```

and enable the vite plugin in the `packages/renderer/vite.config.js`

```javascript
import { fileURLToPath, URL } from "node:url";  
  
import { defineConfig } from "vite";  
import vue from "@vitejs/plugin-vue";  
  
import electron from "vite-plugin-electron";  
  
// https://vitejs.dev/config/  
export default defineConfig({  
  plugins: [  
    vue(),  
    electron({  
      main: {  
        entry: "packages/main/main.js",  
        vite: {  
          build: {  
            outDir: "dist/electron",  
          },  
        },  
      },  
    }),  
  ],  
  resolve: {  
    alias: {  
      "@": fileURLToPath(new URL("./src", import.meta.url)),  
    },  
  },  
});
```

![image](https://user-images.githubusercontent.com/11268952/194939422-263fc134-985e-4aaf-a0fb-fe08d5bbf4f1.png)

Add the `"main"` property to the `packages.json` file:
```json
# ...
"main": "./dist/electron/main.js",
# ...
```

![image](https://user-images.githubusercontent.com/11268952/194939638-c345b950-2643-445a-9b3b-773bb614f4cc.png)

Finally, add a `.env.local` containing the vite dev server url
```env
VITE_DEV_SERVER_URL=http://127.0.0.1:5173/
```

Now running `npm run dev` will open the electron app.

![image](https://user-images.githubusercontent.com/11268952/194939835-62c49e33-259d-46ff-877b-f97f62c61875.png)

## Tailwind

Add the Tailwind package and initialise the configuration file

```sh
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

![image](https://user-images.githubusercontent.com/11268952/194940576-c30dd15b-0f38-4f6d-955e-aaa4ae05af36.png)

Move Tailwind config files to `packages/renderer`

```sh
mv postcss.config.js tailwind.config.js packages/renderer
```

Configure the postcss tailwind plugin in `packages/renderer/postcss.config.js`

```javascript
module.exports = {  
  plugins: {  
    tailwindcss: { config: "./packages/renderer/tailwind.config.js" },  
    autoprefixer: {},  
  },  
};
```

![image](https://user-images.githubusercontent.com/11268952/194940664-c4ce6e67-62b2-4d7e-a6f6-5e68c630a20a.png)

Configure template paths in `packages/renderer/tailwind.config.cjs`

```javascript
/** @type {import('tailwindcss').Config} */  
module.exports = {  
  content: [  
    "./packages/renderer/index.html",  
    "./packages/renderer/src/**/*.{vue,js,ts,jsx,tsx}",  
  ],  
  theme: {  
    extend: {},  
  },  
  plugins: [],  
};
```

![image](https://user-images.githubusercontent.com/11268952/194940720-cab0b91a-a1a9-449e-bead-b6f3ed1940fc.png)

Add the Tailwind directives to `src/assets/main.css`
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

![image](https://user-images.githubusercontent.com/11268952/194940778-e0341b0d-32af-4196-9f50-3242a7230559.png)

Add the Tailwind Prettier plugin for class ordering. 

```sh
npm install -D prettier-plugin-tailwindcss
```

***

## Clean up

Remove all the Vue starter kit components and simplify `src` to the following:

```
rm -rf packages/renderer/public/favicon.ico packages/renderer/src/components/* packages/renderer/src/assets/base.css packages/renderer/src/assets/logo.svg
```

```
.
├── App.vue
├── assets
│  └── main.css
├── components
│  └── .
└── main.js
```

Update the  `App.vue` file as follow:

```vue
<template>  
  <div class="flex h-screen flex-col">  
    <div class="flex flex-col items-center justify-center border-b-2 py-4">  
      <h1 class="text-5xl font-bold text-gray-700">Electron</h1>  
      <h3 class="mt-2 text-3xl text-gray-500">  
        Inter-Process Communication (IPC) Patterns  
      </h3>  
    </div>  
    <div class="flex w-full flex-grow items-center justify-center">  
      <!-- Components -->  
    </div>  
  </div>  
</template>  
  
<script setup>  
// Imports  
</script>
```

***

## Implement a CSP policy Header

Electron warns of the following:

![image](https://user-images.githubusercontent.com/11268952/194941617-4b74abf4-00c9-4b0a-80fc-85466131ddb9.png)

The following guide can be followed to [define a Content Security Policy](https://www.electronjs.org/docs/latest/tutorial/security#7-define-a-content-security-policy) header.

Update `packages/main/main.js` as follow:

```javascript
const { app, BrowserWindow, session } = require("electron");

// ...

app.whenReady().then(() => {  
  // ... 
  
  session.defaultSession.webRequest.onHeadersReceived((details, callback) => {  
    callback({  
      responseHeaders: {  
        ...details.responseHeaders,  
        "Content-Security-Policy": ["script-src 'self'"],  
      },  
    });  
  });
 
});
// ...
```

![image](https://user-images.githubusercontent.com/11268952/194941672-debacabf-8efe-4fd5-a045-353d68d070e6.png)


***

# Inter-Process Communication (IPC) Patterns

There are three IPC patterns in electron for communication between the Main process and the Renderer process. https://www.electronjs.org/docs/latest/tutorial/ipc 
- Renderer to Main (one-way)
- Renderer to Main (two-way)
- Main to Renderer

## Preload
Before starting, it is required to define the preload script for the vite plugin for electron in `packages/renderer/vite.config.js` .

```javascript
// ...
  
// https://vitejs.dev/config/  
export default defineConfig({  
  plugins: [  
    vue(),  
    electron({  
      main: {  
        // ...
      },  
      preload: {  
        input: "packages/preload/preload.js",  
        vite: {  
          build: {  
            outDir: "dist/electron",  
          },  
        },  
      },  
    }),  
  ],  
  resolve: {  
    // ...
  },  
});
```

![image](https://user-images.githubusercontent.com/11268952/194942294-d52e9a1c-a58e-4b02-81f0-fb2b44e9873e.png)

In addition, it is also required to as attach this script to the renderer process in `packages/main/main.js`.
```javascript
const { app, BrowserWindow, session } = require("electron");  
const path = require("path");  
  
const createWindow = () => {  
  const win = new BrowserWindow({  
    width: 800,  
    height: 600,  
    webPreferences: {  
      preload: path.join(__dirname, "preload.js"),  
    },  
  });
```

![image](https://user-images.githubusercontent.com/11268952/194942345-9d74d439-924e-4378-b629-030989cbb3b9.png)

## Vue Components

To demonstrate each pattern, let's first list each pattern through implementing a Vue component `ListItem`.
Update `App.vue` with the following:
```vue
<div class="flex w-full flex-grow items-center justify-center">  
  <ul role="list" class="w-2/4 divide-y divide-gray-200">  
    <ListItem>
      Renderer to Main (one-way)
    </ListItem>
    <ListItem>
      Renderer to Main (two-way)
    </ListItem>
    <ListItem>
      Main to Renderer
    </ListItem>  
  </ul>  
</div>

<!-- ... -->

<script setup>  
import ListItem from "./components/ListItem.vue";  
</script>
```

![image](https://user-images.githubusercontent.com/11268952/194942472-557f0578-7b55-45a5-b1e0-7518d428c154.png)

The `ListItem` is a content distribution component with a slot:

```vue
<template>  
  <li class="py-4">  
    <div  
      class="flex justify-center rounded-xl border-2 border-dashed border-gray-300 bg-white py-2 text-gray-600"  
    >  
      <slot />  
    </div>  
  </li>  
</template>  
  
<script>  
export default {  
  name: "ListItem",  
};  
</script>
```

This will result in the following starting point. 

![image](https://user-images.githubusercontent.com/11268952/194942553-a604a9ee-baf7-441d-b288-198c6fa67639.png)

## IPC Patterns

Each of the patterns will have three parts 
1. A Vue component in the Renderer process, 
2. The exposed API in the preloader the `contextBridge` module, and
3. The logic in the Main process.

### Renderer to Main (one-way)
Takes a form input running in the renderer process and updates the window title in the main process. 

#### Renderer

The Vue component(`packages/renderer/src/components/RendererToMain1.vue`) looks as follow:

```vue
<template>  
  <div class="flex w-80 flex-col text-center">  
    <h1 class="font-bold">Renderer to Main (one-way)</h1>  
    <form @submit.prevent="one_way" class="my-2 flex">  
      <label for="title" class="sr-only">Title</label>  
      <input  
        ref="input"  
        id="title"  
        name="title"  
        type="text"  
        class="w-full rounded-md border border-gray-300 px-3 py-1.5 text-sm placeholder-gray-400 shadow-sm focus:border-indigo-500 focus:ring-1 focus:ring-indigo-500 focus-visible:outline-none"  
        placeholder="Title"  
      />  
      <div class="mt-3 mt-0 ml-3 flex-shrink-0 rounded-md shadow">  
        <button  
          type="submit"  
          class="flex w-full items-center justify-center rounded-md border border-transparent bg-indigo-600 px-3 py-1.5 text-sm text-base font-medium text-white hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:ring-offset-2"  
        >  
          Change Title  
        </button>  
      </div>  
    </form>  
  </div>  
</template>  
  
<script>  
export default {  
  name: "RendererToMain1",  
  methods: {  
    one_way(submitEvent) {  
      this.$refs.input.focus();  
      window.preload.setTitle(submitEvent.target.elements.title.value);  
    },  
  },  
};  
</script>
```

#### Preload

The `contextBridge` exposes the following API for the renderer to **send** on the `set-title` channel:

```javascript
/* preload.js */

const { contextBridge, ipcRenderer } = require("electron");  
  
contextBridge.exposeInMainWorld("preload", {  
  setTitle: (title) => ipcRenderer.send("set-title", title),  
});
```

#### Main

The Main process will call the `setTitle` function when an event is received **on** the `set-title` channel.

```javascript
/* main.js */

const { /* ... */ , ipcMain } = require("electron");

// ...


// Renderer to Main (one-way)  
// Set the window title from the renderer  
const setTitle = (event, title) => {  
  const webContents = event.sender;  
  const win = BrowserWindow.fromWebContents(webContents);  
  win.setTitle(title);  
};

app.whenReady().then(() => {
  // Renderer to Main (one-way)  
  ipcMain.on("set-title", setTitle);  
  
// ...
  
  createWindow();
}
// ...
```

![image](https://user-images.githubusercontent.com/11268952/194943359-3168352a-505c-4fcf-8eca-c93e2d0148cb.png)

#### App.vue

Import the new component to the `App.vue` component.

```vue
<template>  
  <!-- ... -->
        <ul role="list" class="w-2/4 divide-y divide-gray-200">%%  
          <ListItem>  
            <RendererToMain1 />  
          </ListItem>  
          <ListItem> Renderer to Main (two-way) </ListItem>  
          <ListItem> Main to Renderer </ListItem>  
        </ul>
  <!-- ... -->
</template>  
  
<script setup>  
import ListItem from "./components/ListItem.vue";  
import RendererToMain1 from "./components/RendererToMain1.vue";  
</script>
```

### Renderer to Main (two-way)

A `ping` button in the renderer process when clicked will receive a `pong` from the main process.

#### Renderer

The Vue component (`packages/renderer/src/components/RendererToMain2.vue`) looks as follow:

```vue
<template>  
  <div class="flex w-80 flex-col text-center">  
    <h1 class="font-bold">Renderer to Main (two-way)</h1>  
    <div class="my-2 flex justify-center">  
      <div class="mr-3 flex flex-shrink-0">  
        <button  
          :disabled="pinging"  
          @click="ping"  
          type="submit"  
          class="flex items-center justify-center rounded-md border border-transparent bg-indigo-600 px-11 py-1.5 text-sm text-base font-medium text-white hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:ring-offset-2 disabled:opacity-50 disabled:hover:bg-indigo-600"  
        >  
          Ping  
        </button>  
      </div>  
      <p v-if="!response" class="flex w-full items-center text-sm">  
        Main is waiting...  
      </p>  
      <p v-else class="flex w-full items-center text-sm">  
        {{ response }}  
      </p>  
    </div>  
  </div>  
</template>  
  
<script>  
export default {  
  name: "RendererToMain2",  
  data() {  
    return {  
      response: null,  
      pinging: false,  
    };  
  },  
  methods: {  
    async ping() {  
      this.pinging = true;  
  
      this.response = await window.preload.ping();  
  
      setTimeout(() => {  
        this.response = null;  
        this.pinging = false;  
      }, 750);  
    },  
  },  
};  
</script>
```

#### Preload

The `contextBridge` exposes the following API for the renderer to **invoke** the `ping` channel:

```javascript
/* preload.js */

const { contextBridge, ipcRenderer } = require("electron");  
  
contextBridge.exposeInMainWorld("preload", {  
  ping: () => ipcRenderer.invoke("ping"), 
});
```

#### Main

The Main process will call the `pong` function by handling the `ping` channel.

```javascript
/* main.js */

// ...

// Renderer to Main (two-way)  
// Main responds to ping  
const pong = () => {  
  return "Pong from Main.";  
};

app.whenReady().then(() => {
  // Renderer to Main (two-way)  
  ipcMain.handle("ping", pong);
  
// ...
  
  createWindow();
}
// ...
```

#### App.vue

As with the Renderer to Main (one-way) Import the new component to the `App.vue` component.

```vue
<template>  
  <!-- ... -->
        <ul role="list" class="w-2/4 divide-y divide-gray-200">%%  
          <ListItem>  
            <RendererToMain1 />  
          </ListItem>  
          <ListItem>
            <RendererToMain2 />  
          </ListItem>  
          <ListItem> Main to Renderer </ListItem>  
        </ul>
  <!-- ... -->
</template>  
  
<script setup>  
import ListItem from "./components/ListItem.vue";  
import RendererToMain1 from "./components/RendererToMain1.vue";
import RendererToMain1 from "./components/RendererToMain2.vue";
</script>
```

### Main to Renderer

Open a file explorer dialog using menu button to read the file's name and send it to the Renderer process to be displayed.
Optional: The renderer will respond back using a callback function.

#### Renderer

The Vue component looks as follow:

```vue
<template>  
  <div class="flex-col text-center">  
    <p class="font-bold">Main to Renderer</p>  
    <p v-if="!file" class="mt-1">  
      Use <span class="font-bold text-indigo-500">⌥ + ⌘ + F</span> to select a  
      file  
    </p>  
    <p v-else class="mt-1">  
      Selected file: <span class="font-bold text-indigo-500">{{ file }}</span>  
    </p>  
  </div>  
</template>  
  
<script>  
export default {  
  name: "MainToRenderer",  
  data() {  
    return {  
      file: null,  
    };  
  },  
  mounted() {  
    // handle reply from the backend  
    window.preload.onFileSelected((_event, value) => {  
      this.file = value;  
  
      // Optional: returning a reply through callback. 
      _event.sender.send("file-displayed", true);  
    });  
  },  
};  
</script>
```

#### Preload

The `contextBridge` exposes the following API for the renderer to wait **on** the `send-filename` channel:

```javascript
/* preload.js */

const { contextBridge, ipcRenderer } = require("electron");  
  
contextBridge.exposeInMainWorld("preload", {  
  onFileSelected: (callback) => ipcRenderer.on("send-filename", callback),
});
```

#### Main

The Main process requires to add application menu items with a **click** function call for the `selectFile` function. This function send the filename to the renderer **on** the `send-filename` channel.
The Main process will also wait for an event  **on** the `file-displayed` channel which the renderer will emit to using the callback. 

```javascript
/* main.js */

const { /* ... */ , Menu, dialog } = require("electron");

// ...

let win;  // Define window to access the instance in other areas of main
const createWindow = () => {  
  win = new BrowserWindow({ /* ... */ }); 
  // ..
};

// Add a menu item  
const createMenu = () => {  
  const menu = Menu.buildFromTemplate([  
    { role: "appMenu" },  
    { role: "fileMenu" },  
    { role: "editMenu" },  
    { role: "viewMenu" },  
    { role: "windowMenu" },  
    {  
      label: "Main",  
      submenu: [  
        {  
          label: "Read Filename",  
          accelerator: "Alt+CommandOrControl+f",  
          click: selectFile,  
        },  
      ],  
    },  
  ]);  
  
  Menu.setApplicationMenu(menu);  
};

// Main to Renderer  
// Send selected filename to renderer  
const selectFile = () => {  
  const selectedFilesArray = dialog.showOpenDialogSync({  
    title: "Select a file",  
    properties: ["openFile"],  
  });  
  
  if (typeof selectedFilesArray === "undefined") return;  
  
  const selectedFilePath = selectedFilesArray.pop();  
  const selectedFile = selectedFilePath.match(/([^/]+)$/g)[0];  
  
  win.webContents.send("send-filename", selectedFile);  
};

app.whenReady().then(() => {
  
  // Optional callback response received from Main to Renderer pattern  
  ipcMain.on("file-displayed", (_event, value) => {  
    console.log(value); // will print value to Node console
  });
  	
  // ...
  
  createWindow();
  createMenu();
}
// ...
```

#### App.vue

As before, import the new component to the `App.vue` component.

```vue
<template>  
  <!-- ... -->
        <ul role="list" class="w-2/4 divide-y divide-gray-200">%%  
          <ListItem>  
            <RendererToMain1 />  
          </ListItem>  
          <ListItem>
            <RendererToMain2 />  
          </ListItem>  
          <ListItem>
            <MainToRenderer />  
          </ListItem>  
        </ul>
  <!-- ... -->
</template>  
  
<script setup>  
import ListItem from "./components/ListItem.vue";  
import RendererToMain1 from "./components/RendererToMain1.vue";
import RendererToMain1 from "./components/RendererToMain2.vue";
import MainToRenderer from "./components/MainToRenderer.vue";
</script>
```

This will finally result in an Electron App which demonstrates each of the previously discussed IPC patterns.
![image](https://user-images.githubusercontent.com/11268952/195028302-ffa11a2e-bc6b-4f36-91b2-acfb9c39123e.png)

# Electron Forge
Electron Forge is a complete tool for creating, publishing, and installing modern Electron applications.

Install Electron Forge

```sh
npm install --save-dev @electron-forge/cli
npx electron-forge import
```

![image](https://user-images.githubusercontent.com/11268952/195002958-278bb8b4-cd55-43fc-a17b-b8a4a2cc60b5.png)

`packages.json` will have been modified, but a few additional modifications are also required. 

```yaml
{  
  # ...
    "package": "npm run build && electron-forge package",  
    "make": "npm run build && electron-forge make"  
  },  
  "dependencies": {  
    # ... 
  },  
  "devDependencies": {  
    # ...
  },  
  "config": {  
    "forge": {  
      "packagerConfig": {  
        "ignore": [  
        "^/packages$",  
        "^/.env.*",  
        "^/.idea$",  
        "^/.gitignore",  
        "^/.eslintrc.cjs",  
        "^/.prettierrc.json",  
        "^/README.md$",  
        "^/vite.*$"  
        ]  
      },
      # ...
    }  
  }  
}
```

![image](https://user-images.githubusercontent.com/11268952/195003061-6cbbe622-b68d-486b-9ea0-2c11b261755d.png)

# Conclusion

This is how to setup a starting point for building an Electron App which runs Vue with Vite as well as example Electron IPC patterns. There is still a lot that needs to happen in terms of packaging, so refer to the [Electron Forge documentation](https://www.electronforge.io/).
