
2025-04-16 13:37

Status:

Tags:

# Three.js

```cmd
npm create vite@latest threejs-transformations -- --template react

```

vite is a local development server written by Evan You, the creator of Vue.js, and used by default by Vue and for React project templates.

ou used **Vite** (pronounced like “vite” = “fast” in French) to create a new **React** project:

- `vite@latest` → downloads the latest version of the Vite scaffolding tool
    
- `threejs-transformations` → the name of the folder/project it creates
    
- `--template react` → tells Vite to build a React-ready project (with JSX, component structure, etc.)

**Outcome**: You get a lightweight React boilerplate set up in seconds — faster than Create React App.

``` bash
cd threejs-transformations
```

✅ You’re now inside the folder where the app lives and can run or modify it.

```shell
npm install
npm install three @react-three/fiber @react-three/drei
npm run dev
```

- This reads the `package.json` file and installs all the dependencies listed (e.g. React, React DOM, Vite’s tooling).
- These are what let you draw and animate 3D objects in React — just like you did in Processing.
- This starts the Vite development server.
# References