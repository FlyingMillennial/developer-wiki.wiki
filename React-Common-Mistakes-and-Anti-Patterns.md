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

`setState()` is asynchronous!  If you call `setState()` and then immediately try to use the new state, it won't be there yet.  Instead, if you want to react to the change of a state variable you need to use a `useEffect()` hook.

## Setting state in useEffect() when tracking specific state

While not ALWAYS an anti-pattern, it should be avoided.  Why? Because if you're calling `setState()` within a `useEffect()` callback that is fired in response to another state variable changing, the change in the original state variable effectively causes TWO re-render cycles.  

```javascript
const [firstName, setFirstName] = useState("")
const [lastName, setLastName] = useState("")
const [fullName, setFullName] = useState("")

useEffect(() => {
    setFullName(`${firstName} ${lastName}`)
}, [firstName, lastName])  // OOPS! This causes TWO rerenders every time first or last name changes!
```

Typically this is combined with the derived state anti-pattern, so a good solution is to try to refactor the derived state into a getter function.

## Re-render mistakes

You need to carefully consider what the effect of a re-render is.  Non-state variables are re-instantiated, functions are re-defined, etc.  This can lead to unexpected behaviors if your mental model isn't accounting for what's actually happening under the hood.

## Not aborting fetch requests

Fetch requests within `useEffect()` hooks should be aborted when another request is generated with a combination of an `AbortController` and a cleanup callback, avoiding messy issues like debouncing, memory issues, etc:

```javascript
useEffect(() => {
   const controller = new AbortController() // This is our tool to abort the request
   setLoading(true)
   fetch(url, {signal: controller.signal}) // This settings object with 'signal' ties our controller to our fetch request
      .then(setData)
      .catch(setError)
      .finally(() => setLoading(false))

   // useEffect support a cleanup function that is called when it runs concurrently:
   return () => {
      controller.abort() // This reference to the CURRENT context will run the NEXT time useEffect fires
   }
}, [url])
```