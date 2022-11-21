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

## Access the parameters a mocked function was called with
If you want to write assertions about the values a mocked function was called with, you can do that on both directly instantiated `jest.fn()` mocks as well as on imported mocks.  This example is in typescript as there is some special casting required:

```typescript
// Imported mock in typescript
const someArguments = (setQueryParam as jest.Mock).mock.calls[0]
// Regularly instantiated jest.fn()
const someOtherArguments = mockedFunction.mock.calls[0]
```