"Bad" code comes in different flavors.  Identifying what makes code "bad" is the first step in making it better.

## Style
Sometimes code just doesn't look that nice.  This is easily fixable.  While individual style is great for personal projects, at larger organizations there is real value in consistency, even at the superficial level.

- Doesn't conform to formatting standards
- Doesn't follow naming conventions

## Observability / Extensibility / Supportability / Understandability
Code can be functional, but still "bad".  When code is difficult to understand, extend, observe, and reason about, it can actually be MORE problematic to improve than if it simply didn't function.  This is by far the most common kind of "bad" code.

- Is difficult to understand due to naming, lack of comments, organization, etc
- Doesn't use framework features for common problems (rolling your own when pre-rolled is on the shelf)
- Multiple approaches to a single class of problem within one application (state management, logging, etc)
- Concerns not well separated
- Swallows or obfuscates exceptions
- Doesn't have automated tests

## Functionality
When it just doesn't work.  This is more rare in a professional setting, but sad path failures especially do come up.

- Doesn't handle sad paths
- Doesn't handle happy paths
- Doesn't run
- Doesn't compile