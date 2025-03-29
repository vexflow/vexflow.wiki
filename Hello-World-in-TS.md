This guide helps you successfully import `VexFlow` in your TypeScript projects:

```ts
import { StaveNote } from "vexflow";
```

Get the starter project from:

## https://github.com/ronyeh/vexflow-example-typescript-hello-world


To make the `import` keyword work...

`package.json` contains:
```
  "type": "module"
```

`tsconfig.json` contains:
```
  "module": "nodenext",
  "moduleResolution": "nodenext",
```


Let's make an empty project:

```
npm init -y
npm install --save-dev typescript
npx tsc --init
npm install vexflow

mkdir src
cd src/
vi hello.ts
```

Your TypeScript file can contain code like:
```ts
import { StaveNote } from "vexflow";

console.log(StaveNote);
```

or

```ts
import { VexFlow } from "vexflow";

console.log(VexFlow.BUILD);
```

Edit your `package.json` to add **build** and **start** scripts:
```json
  "scripts": {
    "build": "tsc",
    "start": "node build/hello.js"
  },
```

Edit your `tsconfig.json` to specify the input and output directories:
```
    "rootDir": "./src",
    "outDir": "./build",

```

Save, build, and run!

```
npm run build
npm start
```
