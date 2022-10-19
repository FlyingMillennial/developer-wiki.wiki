Taken from this excellent [WebDevSimplified video on React anti-patterns](https://www.youtube.com/watch?v=GGo3MVBFr1A)

## Using state when you don't need to

If you only need state at a specific time, like on a form submission, there's no need to track input values with state and generate all the overhead of re-rendering on every character input.  Instead, use the `useRef()` hook to directly access the value of the input when you need it.

## Not using the function signature of setState()

If you want to access the current state of a state variable within a context where you're calling `setState()` on that same variable, it's important to use the function signature of set state.  The reason is that React batches state updates, so if you do this:

```javascript
const [myState, setState] = useState(1);

const adjustStateForSomeReason = () => {
   // I'm trying to increment by two...
   setState(myState + 1)
   setState(myState + 1) // ultimate value of myState is... 2!
}
```
...you'll be accessing the SAME stored value of `myState` each time.

Instead, to prevent this behavior, you can pass a function with a `currentState` parameter to `setState()`:

```javascript
const [myState, setState] = useState(1);

const adjustStateForSomeReason = () => {
   // I'm trying to increment by two...
   setState((currentState) => {
      return currentState + 1
   })
   setState((currentState) => {
      return currentState + 1
   }) // ultimate value of myState is... 3!
}
```

## State does not update immediately

## Unnecessary useEffect()

## Referential equality mistakes

## Not aborting fetch requests