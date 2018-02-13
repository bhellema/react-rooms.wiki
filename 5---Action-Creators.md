## Action Creators - Helper Functions
https://redux.js.org/docs/recipes/ReducingBoilerplate.html
https://stackoverflow.com/questions/35411423/how-to-dispatch-a-redux-action-with-a-timeout/35415559#35415559

> A common convention is that instead of creation action objects inline in the places where you dispatch the action, you would create functions that generate them.

```
// somewhere in an event handler
dispatch({
  type: 'ADD_TODO',
  text: 'Use Redux'
})
```

You might pull the action into it's own file for better clarity and separation:

```
actionCreators.js
export function addTodo(text) {
  return {
    type: 'ADD_TODO',
    text
  }
}
```

Then you can dispatch it:
```
AddTodo.js
import { addTodo } from './actionCreators'

// somewhere in an event handler
dispatch(addTodo('Use Redux'))
```

By using action creators you can add control logic within the action, and return an appropriate action object.

### Thunks(A thunk is a function that returns a function)
An action that gets returned can be a FUNCTION not just an object.  redux-thunk middleware will handle returns of functions.
https://github.com/gaearon/redux-thunk#whats-a-thunk

### Checkout Redux-Thunk
Redux Thunk middleware allows you to write action creators that return a function instead of an action. The thunk can be used to delay the dispatch of an action, or to dispatch only if a certain condition is met. The inner function receives the store methods dispatch and getState as parameters.

```
An action creator that returns a function to perform asynchronous dispatch:

const INCREMENT_COUNTER = 'INCREMENT_COUNTER';

function increment() {
  return {
    type: INCREMENT_COUNTER
  };
}

function incrementAsync() {
  return dispatch => {
    setTimeout(() => {
      // Yay! Can invoke sync or async actions with `dispatch`
      dispatch(increment());
    }, 1000);
  };
}
```