## Add an npm script to run the tests in debug mode
To debug jest tests is chrome, first add the following to your `package.json` scripts:

`"test: debug": "node --inspect-brk ./node_modules/jest/bin/jest.js --runInBand"`

## Debug the tests in Chrome

- Add a `debugger;` line where you want the debugger to break initially
- Run `npm run test:debug "path-to-test-to-run"` (include quotes around the path)
- Open up chrome and visit `chrome://inspect` and click on "Open dedicated DevTools for Node"
- Click on the 'Resume script execution' button in the upper right corner of the `Sources` tab to run the tests
- The debugger will stop at the debug line you insterted; now you can inspect the code, add additional breakpoints, and figure out what's wrong with your test.


