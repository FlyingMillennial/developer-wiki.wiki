## Mocking a non-default export
You have to override the import's value using `jest.mock()` in the outermost scope of the test, typically right after your imports:

```javascript
import { setQueryParam } from '../../utils/urlUtils';
jest.mock('../../utils/urlUtils');

// Later, after executing the code that depens on setQueryParam...
expect(setQueryParam).toHaveBeenCalled();
```