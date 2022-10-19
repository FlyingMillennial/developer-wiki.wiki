There is an anti-pattern in React called derived state, which is basically the act of saving state that can be calculated from other state.  The problem with this is that you're now obligated to keep those states in sync.

Simple Example:
```javascript
const [stateA, setStateA] = react.useState(5);
const [stateB, setStateB] = react.useState(stateA + 1); //Pretend we ALWAYS want stateB to be stateA + 1

const updateStateA = (num) => {
   setStateA(num);
   setStateB(num + 1); //Oops!  Now everywhere we want to update stateA, we must always remember to update stateB
}
```

...instead, it's a better idea to **calculate** derived state whenever it's needed:

```javascript
const [stateA, setStateA] = react.useState(5);

const getStateB = () => {
   return stateA + 1; //Now we don't need to worry about keeping anything in sync
}
```