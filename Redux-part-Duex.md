Now we know that we use `state` for storing data, and actions to `dispatch` changes, and a `reducer` to organize those actions and orchestrate the transformation of state.

State can be thought of a lot like a simple JavaScript Object, as that is the goal. To keep our entire state of our app in one unified place.

### Actions 
* Enforcing that every change is described as an `action` lets us have a clear understanding of what’s going on in the app. If something changed, we know why it changed. Actions are like breadcrumbs of what has happened. Finally, to tie state and actions together, we write a function called a reducer. Again, nothing magical about it—it’s just a function that takes state and action as arguments, and returns the next state of the app. It would be hard to write such a function for a big app, so we write smaller functions managing parts of the state:
```
function todoApp(state = {}, action) {
  return {
    todos: todos(state.todos, action),
    visibilityFilter: visibilityFilter(state.visibilityFilter, action)
  }
}
```  
### Reducers 
We've specified what actions our app is to perform, now we have to reduce them all to one simplified place to manage state. We do so in a `Reducer` that operates very similar to the `.reduce()` method.
```
function todos(state = [], action) {
  switch (action.type) {
    case ADD_TODO:
      return [
        ...state,
        {
          text: action.text,
          completed: false
        }
      ]
    case TOGGLE_TODO:
      return state.map((todo, index) => {
        if (index === action.index) {
          return Object.assign({}, todo, {
            completed: !todo.completed
          })
        }
        return todo
      })
    default:
      return state
  }
}

function todoApp(state = initialState, action) {
  switch (action.type) {
    case SET_VISIBILITY_FILTER:
      return Object.assign({}, state, {
        visibilityFilter: action.filter
      })
    case ADD_TODO:
      return Object.assign({}, state, {
        todos: todos(state.todos, action)
      })
    case TOGGLE_TODO:
      return Object.assign({}, state, {
        todos: todos(state.todos, action)
      })
    default:
      return state
  }
}
```

Our Reducer organized all the TODO actions into one location and will sort out the order and operations that need to be performed on our application state by using a `switch` that has cases. Each action will have a case that tells the reducer how to handle it.

### Summary
The ability to manage state in one place is a very strong part of React and Redux, it keeps single page apps uniform and allows us to manage state in an effective and scaleable manner. 
We manage state using Actions and Reducers, this way we maintain the pattern of events up and data down. 