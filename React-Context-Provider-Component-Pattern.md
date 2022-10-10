The core of this pattern is that you're going to create a higher-order component which wraps its children in TWO context providers: one for data, and one for a setter function for that data.  Check it out:

```typescript
import { createContext, useState } from "react"

interface IPokemonContext {
    children: JSX.Element[]
}

const defaultName = 'Bulbasaur';

export const PokemonContext = createContext(defaultName);
export const SetPokemonContext = createContext<Function>(() => {});

export const PokemonContextProvider = ({children}:IPokemonContext) => {

    const [pokemonName, setPokemonName] = useState(defaultName);
    
    return (
        <PokemonContext.Provider value={pokemonName}>
            <SetPokemonContext.Provider value={setPokemonName}>
                {children}
            </SetPokemonContext.Provider>
        </PokemonContext.Provider>
    )
}
```

In the example above we're using `useState` to generate a string state value and a setter.  Then we create and export a pair of context providers so that the children components can access both the data and the setter function.

Using them is as easy as passing the exported provider from above into the `useContext` hook:

```typescript
import { useContext } from "react";
import { PokemonContext } from "../utils/PokemonContext";

const ContextViewer = () => {

    const pokemonName = useContext(PokemonContext);

    return (
        <>
            Show context here: {pokemonName}.
        </>
    );
};

export default ContextViewer;
```

```typescript
import React, { useContext, useState } from 'react';
import { SetPokemonContext } from '../utils/PokemonContext';

const ContextSetter = () => {

    let [inputValue, setInputValue] = useState('');
    let setPokemonName = useContext(SetPokemonContext)

    const handleInput = (e:React.ChangeEvent<HTMLInputElement>) => {
        setInputValue(e.target.value);
    };

    const handleClick = () => {
        setPokemonName(inputValue);
    }

    return (
        <>
            <input value={inputValue} onChange={(e) => handleInput(e)} type='text'></input>
            <button onClick={() => handleClick()}>Update Context</button>
        </>
    );
};

export default ContextSetter;
```

Tags: React Context, Design Pattern, React State, Controlled Component, JSX Typescript, Child Typescript, Props Interface