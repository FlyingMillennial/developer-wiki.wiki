**Running through:**
https://www.w3schools.com/python/default.asp

**Next module:**
Python Booleans

### Errors
- IndentationError
- NameError (missing variable)
- SyntaxError
- ValueError (operations or casting)
- TypeError (concatenation)

### JS vs Python Big Differences
- Python doesn't do type coercion; if you do `1 + "1"` you get a TypeError in Python vs "11" in JS.
- Primitive arguments to Python functions are immutable; you can edit objects, but strings, for example, cannot be concatenated by simply modifying the argument; a new string variable needs to be declared and returned.
- JS and Python handle variable declaration and assignment differently.  Consider `x = 10`. Without a declaration, JS assumes you mean to declare a variable, `x` on the global scope, and assign it a value of 10.  This is true regardless of whether we're within the scope of a function or not.  Python, on the other hand, assumes that you mean to declare the variable `x` and assign it the value 10 WITHIN OUR CURRENT SCOPE (be that global or local).  This is the opposite of what JS does.  To tell Python you want to work with the global scope for a given variable within some deeper scope, you need to use the `global` keyword to declare the scope of your variable is global.


### JS vs Python Little Things
- In Python blocks are denoted with indentation, not curly braces.
- Semicolons aren't necessary to end statements
- snake_case is preferred to camelCase
- `True` and `False` Boolean literals are capitalized in python
- Use the `not` keyword instead of `!` for Boolean inversion

### JS vs Python Similarities
- Both interpreted languages
- Both loosely typed
- Both support first-class and higher-order functions