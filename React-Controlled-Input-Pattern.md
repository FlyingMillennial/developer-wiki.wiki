When you want the value of an input bound to a state value in React, you need to use the Controlled Input Pattern.  All it is is capturing the change event that is raised whenever the value of the input changes and using the value off of that event as an argument to a state setter function.

```typescript
import React, { useState } from 'react';

const InputCompoenent = () => {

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