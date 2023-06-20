## Get a handle on your sad paths

Often applications that are "bad" or "a mess" do a poor job of handling error scenarios and logging.  Attacking that problem first, before trying to modify functionality, can pay huge dividends and set you up for success as you proceed to refactor the application and make improvements.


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