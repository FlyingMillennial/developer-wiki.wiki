## Update with useState()

When you want the value of an input bound to a state value in React, you need to use the Controlled Input Pattern.  All it is is capturing the change event that is raised whenever the value of the input changes and using the value off of that event as an argument to a state setter function.

```typescript
import React, { useState } from 'react';

const InputComponent = () => {

    let [inputValue, setInputValue] = useState('');

    const handleInput = (e:React.ChangeEvent<HTMLInputElement>) => {
        setInputValue(e.target.value);
    };

    return (
        <>
            <input value={inputValue} onChange={(e) => handleInput(e)} type='text'></input>
        </>
    );
};
```

## Update with useRef()

There's actually a better way to do this without having to use `useState()`.  In instances where we have a simple controlled input that we want to grab the value off of, we can use the `useRef()` hook to get access to the value of the input, which is more performant since it doesn't engage React's change detection.

```javascript
import React, { useRef} from 'react';

const InputComponent = () => {

    const inputRef = useRef();

    const doSomethingWithInputValue = () => {
        const myValue = inputRef.current.value;
        inputRef.current.value = "";
    };

    return (
        <>
            <input ref={inputRef} type='text'></input>
        </>
    );
};
```