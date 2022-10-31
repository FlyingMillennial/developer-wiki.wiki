Strict mode is an attempt to future-proof React applications against upgrades that will change how it behaves under the hood to improve performance.

[Strict mode documentation](https://reactjs.org/docs/strict-mode.html)

It only changes your app's behavior in development mode, so don't worry about prod getting screwed up. The really pesky behavior is:

* It will run your function components, effects, render cycles, etc... twice.  This will key you in to when things aren't properly cleaned up, when you have unintended side-effects, etc.