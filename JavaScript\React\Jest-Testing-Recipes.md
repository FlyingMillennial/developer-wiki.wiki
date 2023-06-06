## Basic React Component Test

It's important to use the `act()` function for rendering and to clean up after each test to avoid confusing behavior, but all in all, pretty basic:

```javascript
import React from "react";
import { render, unmountComponentAtNode } from "react-dom";
import { act } from "react-dom/test-utils";

let container = null;
beforeEach(() => {
  container = document.createElement("div");
  document.body.appendChild(container);
});

afterEach(() => {
  // cleanup on exiting
  unmountComponentAtNode(container);
  container.remove();
  container = null;
});

it("", () => {
  act(() => {
    render(<MyAwesomeComponent />, container);
  });
  expect(1+1).toEqual(2);
});
```

## Mocking an imported item
You have to override the import's value using `jest.mock()` in the outermost scope of the test or in a `beforeAll()` block:

```javascript
import { setQueryParam } from '../../utils/urlUtils';
jest.mock('../../utils/urlUtils');

// Later, after executing the code that depens on setQueryParam...
expect(setQueryParam).toHaveBeenCalled();
```

...you can also pass a callback to mock some specific behavior:

```javascript
jest.mock('../../utils/urlUtils', () => {
   return () => {
      // Do some custom action or return an expected object
   }
});
```

...further, if you the import you want to mock returns a promise, you can use `jest.fn()` along with a callback that returns `Promise.resolve(myThing)` like so:

```javascript
// Call mock() with jest.fn() with an anonymous arrow function that returns a resolved promise with our data
jest.mock('../../api/searchResultsClient', () => jest.fn(() => Promise.resolve(mockData)));
```

## Access the parameters a mocked function was called with
If you want to write assertions about the values a mocked function was called with, you can do that on both directly instantiated `jest.fn()` mocks as well as on imported mocks.  This example is in typescript as there is some special casting required:

```typescript
// Imported mock in typescript
const someArguments = (setQueryParam as jest.Mock).mock.calls[0]
// Regularly instantiated jest.fn()
const someOtherArguments = mockedFunction.mock.calls[0]
```

## Awaiting an asynchronous callback within an a component
If you've written a component that contains a callback that fires on a user action (`click`, etc), and that callback executes some async code, you need to handle that in a specific way when writing tests.  Without some extra setup, your assertions will run prior to your event callback completing.  You need to mark the callback passed to `it()` as async, as well as using an `await act()` function, likewise marking the callback as async:

```typescript
it('should test some async code', async () => {
   //...setting up the test

   await act( async() => {
      //...do some aynchronous stuff, which will run to completion prior to exiting this block
   });

   //...performing some assertions
});
```