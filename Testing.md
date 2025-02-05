Test thoroughly before making new releases!

1. First, make sure you are in the correct repository:
```
❯ git remote -v
origin	git@github.com:vexflow/vexflow.git (fetch)
origin	git@github.com:vexflow/vexflow.git (push)
```
2. Run the test script: `grunt test`
```
❯ grunt test
Running "clean:build" (clean) task
>> 0 paths cleaned.

Running "webpack:debug" (webpack) task
asset vexflow-debug-with-tests.js 2.78 MiB [emitted] (name: vexflow-debug-with-tests) 1 related asset
asset vexflow-debug.js 1.87 MiB [emitted] (name: vexflow-debug) 1 related asset
runtime modules 1.74 KiB 8 modules
modules by path ./src/ 1.69 MiB
  modules by path ./src/*.ts 962 KiB 90 modules
  modules by path ./src/fonts/*.ts 773 KiB
    ./src/fonts/academico.ts 29.6 KiB [built] [code generated]
    + 5 modules
modules by path ./tests/*.ts 709 KiB
  ./tests/vexflow_test_helpers.ts 13.2 KiB [built] [code generated]
  ./tests/index.ts 2.98 KiB [built] [code generated]
  ./tests/accidental_tests.ts 48.2 KiB [built] [code generated]
  ./tests/annotation_tests.ts 19.9 KiB [built] [code generated]
  + 67 modules
modules by path ./entry/*.ts 4.32 KiB
  ./entry/vexflow-debug.ts 1.93 KiB [built] [code generated]
  ./entry/vexflow-debug-with-tests.ts 2.39 KiB [built] [code generated]
webpack 5.94.0 compiled successfully in 1829 ms

Running "qunit:files" (qunit) task
Testing tests/flow-headless-browser.html ...................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................OK
>> 1827 tests completed in 3807ms, with 0 failed, 0 skipped, and 0 todo.

Done.
```

3. Run the full `grunt` build:
```
❯ grunt
Running "clean:build" (clean) task
>> 1 path cleaned.

Running "eslint:target" (eslint) task

Running "webpack:prodAndDebug" (webpack) task
asset vexflow.js 1.08 MiB [emitted] [minimized] [big] (name: vexflow) 1 related asset
asset vexflow-bravura.js 711 KiB [emitted] [minimized] [big] (name: vexflow-bravura) 1 related asset
asset vexflow-core.js 329 KiB [emitted] [minimized] [big] (name: vexflow-core) 1 related asset
orphan modules 1.69 MiB [orphan] 96 modules
runtime modules 1.81 KiB 9 modules
cacheable modules 3.95 MiB
  ./entry/vexflow.ts + 96 modules 1.7 MiB [built] [code generated]
  ./entry/vexflow-core.ts + 90 modules 962 KiB [built] [code generated]
  ./entry/vexflow-bravura.ts + 93 modules 1.31 MiB [built] [code generated]

WARNING in asset size limit: The following asset(s) exceed the recommended size limit (244 KiB).
This can impact web performance.
Assets:
  vexflow.js (1.08 MiB)
  vexflow-core.js (329 KiB)
  vexflow-bravura.js (711 KiB)

WARNING in entrypoint size limit: The following entrypoint(s) combined asset size exceeds the recommended limit (244 KiB). This can impact web performance.
Entrypoints:
  vexflow (1.08 MiB)
      vexflow.js
  vexflow-core (329 KiB)
      vexflow-core.js
  vexflow-bravura (711 KiB)
      vexflow-bravura.js


WARNING in webpack performance recommendations:
You can limit the size of your bundles by using import() or require.ensure to lazy load some parts of your application.
For more info visit https://webpack.js.org/guides/code-splitting/

webpack 5.94.0 compiled with 3 warnings in 3103 ms

asset vexflow-debug-with-tests.js 2.78 MiB [emitted] (name: vexflow-debug-with-tests) 1 related asset
asset vexflow-debug.js 1.87 MiB [emitted] (name: vexflow-debug) 1 related asset
runtime modules 1.74 KiB 8 modules
modules by path ./src/ 1.69 MiB
  modules by path ./src/*.ts 962 KiB 90 modules
  modules by path ./src/fonts/*.ts 773 KiB
    ./src/fonts/academico.ts 29.6 KiB [built] [code generated]
    + 5 modules
modules by path ./tests/*.ts 709 KiB
  ./tests/vexflow_test_helpers.ts 13.2 KiB [built] [code generated]
  ./tests/index.ts 2.98 KiB [built] [code generated]
  ./tests/accidental_tests.ts 48.2 KiB [built] [code generated]
  ./tests/annotation_tests.ts 19.9 KiB [built] [code generated]
  + 67 modules
modules by path ./entry/*.ts 4.32 KiB
  ./entry/vexflow-debug.ts 1.93 KiB [built] [code generated]
  ./entry/vexflow-debug-with-tests.ts 2.39 KiB [built] [code generated]
webpack 5.94.0 compiled successfully in 2755 ms

Running "build:esm" task
ESM: Building to ./build/esm/
TypeScript: Compiling 175 files...
Writing ESM version data to vexflow/build/esm/src/version.js

Running "build:types" task
Types: Building *.d.ts files in build/types/
TypeScript: Compiling 100 files...

Done.
```

