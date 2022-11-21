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