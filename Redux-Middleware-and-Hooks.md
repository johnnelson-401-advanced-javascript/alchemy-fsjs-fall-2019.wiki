# Middleware and Hooks
The use of middleware and hooks is similar to how we've been doing it, however now that redux has helped us keep the state and data flow uniform we have to use some different methods to ensure it remains that way. We wrap our app in a `<Provider>` like we did with `connect()` in order to ensure our component has access to the tree.
```
const store = createStore(rootReducer)

ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.getElementById('root')
)
```

Then we can use similar methods like `useSelector` to effectively mapStateToProps. 
```
 const result : any = useSelector(selector : Function, equalityFn? : Function)
```
### There are differences and exceptions to useSelector and mapStateToProps

  
 
* The selector may return any value as a result, not just an object. The return value of the selector will be used as the return value of the `useSelector()` hook.
* When an action is dispatched, `useSelector()` will do a reference comparison of the previous selector result value and the current result value. If they are different, the component will be forced to re-render. If they are the same, the component will not re-render.
* The selector function does not receive an ownProps argument. However, props can be used through closure (see the examples below) or by using a curried selector.
* Extra care must be taken when using memoizing selectors (see examples below for more details).
* `useSelector()` uses strict === reference equality checks by default, not shallow equality (see the following section for more details).   

  
A very simple example is to get counter from state.
```
import React from 'react'
import { useSelector } from 'react-redux'

export const CounterComponent = () => {
  const counter = useSelector(state => state.counter)
  return <div>{counter}</div>
}
```
