# Hello World in TypeScript

This guide helps you get set up so that you can:

```
import { StaveNote } from "vexflow";
```

Get the starter project from: https://github.com/ronyeh/vexflow-example-typescript-hello-world

Key Points:
* package.json contains "type": "module"
* tsconfig.json contains
  * "module": "nodenext",
  * "moduleResolution": "nodenext",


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
```
import { StaveNote } from "vexflow";

console.log(StaveNote);
```

or

```
import { VexFlow } from "vexflow";

console.log(VexFlow.BUILD);
```

Save, build, and run!

```
npm run build
npm start
```
