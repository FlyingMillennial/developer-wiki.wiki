It's pretty easy to configure a state implementation that follows the redux pattern with just native hooks.  Imagine a todo application.  We'd put a `/state` directory in with two files: `reducer.js` and `ReduxProvider.jsx`.  

- In `reducer.js` we define our actions, our reducer, and our initial state. This is all vanilla JavaScript and can be easily refactored into individual functions for testing and management as we grow.
- In `ReduxProvider.jsx` we create contexts for both the dispatch function as well as the todos themselves, then use the `useReducer()` hook to instantiate our state object and dispatch function to pass to those providers.  
- In App.js, all we have to do is wrap our top-level component in the `ReduxProvider` and now all our nested components have access to our state and our dispatch function.
- Finally, in some deeply nested component we can access our state and dispatch function.

Code snippets below, working code in [This Repo](https://github.com/FlyingMillennial/use-reducer-test).

```javascript
//reducer.js
export const ACTIONS = {
    ADD_TODO: 'add_todo',
    DELETE_TODO: 'delete_todo',
    TOGGLE_TODO: 'toggle_todo'
}

export const reducer = (todos, action) => {
    switch(action.type) {
        case ACTIONS.ADD_TODO:
            return [...todos, {name: action.payload, id: Date.now(), done: false}];
        case ACTIONS.DELETE_TODO:
            return todos.filter((todo) => {
                return todo.id !== action.payload;
            });
        case ACTIONS.TOGGLE_TODO:
            return todos.map((todo) => {
                if (todo.id === action.payload) {
                    todo.done = !todo.done
                }
                return todo;
            });
    }
}

export const initialState = [
    {name: "Feed the dog", id: Date.now(), done: false}
];
```
```javascript
//ReduxProvider.jsx
import React, { createContext, useReducer } from 'react';
import { initialState, reducer } from './reducer';

export const DispatchContext = createContext(() => {});
export const TodoContext = createContext([]);

const ReduxProvider = ({children}) => {
    const [todos, dispatch] = useReducer(reducer, initialState)

    return (
        <DispatchContext.Provider value={dispatch}>
            <TodoContext.Provider value={todos}>
                {children}
            </TodoContext.Provider>
        </DispatchContext.Provider>
    );
};

export default ReduxProvider;
```
```javascript
//App.js
import NestedComponentOne from "./components/NestedComponentOne";
import ReduxProvider from "./state/DispatchProvider";

function App() {

  return (
    <ReduxProvider>
      <NestedComponentOne />
    </ReduxProvider>
  )

}

export default App;
```
```javascript
//TodoList.jsx
import React, { useContext } from 'react';
import { DispatchContext, TodoContext } from "../state/DispatchProvider";
import { ACTIONS } from "../state/reducer"

const TodoList = () => {
    const todos = useContext(TodoContext);
    const dispatch = useContext(DispatchContext);

    const handleClick = (id) => {
        dispatch({type: ACTIONS.TOGGLE_TODO, payload: id})
      }
    
      const handleDelete = (id) => {
        dispatch({type: ACTIONS.DELETE_TODO, payload: id})
      }

    return (
        <ul>
            {todos.map((todo) => {
            return (<li onClick={() => {handleClick(todo.id)}} key={todo.id}>{todo.name} {todo.done ? 'DONE' : 'NOT DONE'} 
                    <button onClick={() => {handleDelete(todo.id)}}>DELETE</button></li>);
            })}
      </ul>
    );
};

export default TodoList;
```