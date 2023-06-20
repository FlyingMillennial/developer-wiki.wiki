Often applications that are "bad" or "a mess" do a poor job of handling error scenarios and logging.  This makes it a challenge to modify the code and release those changes with any degree of confidence that you've made things better (or at least not made things worse).

Attacking that problem first, before trying to modify functionality, can pay huge dividends and set you up for success as you proceed to refactor the application and make improvements.

### Procedure
Naming a thing demystifies that thing.  Uncertainty about application issues can be dramatically reduced by naming and logging the existing error flow prior to addressing the issues themselves.

1. Understand and uniquely identify your error scenarios with names
1. Establish constants to identify those scenarios within the application and create robust comments on the nature of those scenarios
1. Establish a logging mechanism to track those scenarios and any necessary context around them
1. Refactor the application's error handling to make use of those identification constants and logging mechanisms, being careful to declaratively separate error concerns from the main flow of the application so the WHAT and WHY are clear, but the HOW is abstracted.
1. Deploy these changes independent from any bug fixes or functional refactoring

### Benefits
This approach has a number of benefits that can be gained with minimal risk of regression issues:

- Developers gain an understanding of the code implementation
- Team gains an understanding of the core business rules
- Developers get experience with the build and deploy processes
- Provides a baseline for current error counts to compare with ongoing updates
- Establishes a repeatable pattern for handling and logging errors
- Backlog of tech debt and refactoring almost populates itself

### Example
Imagine you're working on an existing UI application that a client wants to add features to.  At first glance the code is a mess and we know anecdotally that the application fails regularly with obtuse or non-existent error messaging.  A great first step would be to handle any scenario where asynchronous data calls fail.  So often we see code that resembles:

```JavaScript
fetchSomeData.then( (error, data) => {
  if (!error) {
    // do some stuff
  }
})
```

This is a great place to establish a pattern for handling errors.  Based on the API we're calling, we can name some errors:

```JavaScript
const applicationErrors = {
   // Error when we fail to successfully fetch user data
   fetchUserDataError: 'fetchUserDataError',

   // Error when we fail to successfully application config data
   fetchConfigDataError: 'fetchConfigDataError',

   // Error when we fail to successfully update user data
   updateUserDataError: 'updateUserDataError'
}
```

...and use that, along with some injected error handling, to modify all of our asynchronous calls:

```JavaScript
import errorHandler from './error-handler';
import applicationErrors from './constants';

fetchSomeData.then( (error, data) => {
  if (error) {
    const someErrorContext = error.something;
    errorHandler(applicationErrors.fetchUserDataError, someErrorContext)
  }
  // do some stuff
})
```

We can use this errorHandler to abstract away all the specifics of logging, displaying messages to the user, etc, and focus on our logic moving forward.  Implementing this change will force us to learn business logic, release procedures, nooks and crannies of the code, and put us in a good spot to move forward with confidence.