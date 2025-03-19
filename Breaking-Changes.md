# 5.0.0
- Namespace change for CJS builds: `Vex.Flow` => `VexFlow`
  - See this example: https://jsfiddle.net/ronyeh/9w7nL56q/7/
  - Older versions of VexFlow exported a global `Vex` object which contained a `Flow` object.
  - Now, the library exports a `VexFlow` object. Try: `console.log(window.VexFlow)` or `console.dir(window.VexFlow)`.

- Renamed `drawSignoFixed(stave: Stave, x: number)` => `drawSegnoFixed(stave: Stave, x: number)`
  - See PR https://github.com/vexflow/vexflow/pull/81/
  - This typo has been around since [version 3.0.9](https://github.com/0xfe/vexflow/blob/3.0.9/src/staverepetition.js#L95)