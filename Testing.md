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