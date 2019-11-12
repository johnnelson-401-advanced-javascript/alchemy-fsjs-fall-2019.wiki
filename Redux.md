# Redux 

* The state of your whole application is stored in an object tree within a single Redux store.
* `State` is read-only:
* The only way to change the state is to emit an `action`, an object describing what happened.
* To specify how the state tree is transformed by actions, you write pure reducers.

The reading example uses a Bank as the metaphor for redux. Where the Vault is `state`, and the cashier is our `reducer`. A user can't just go grab their money (or data) out of the vault (or state) without following a procedure that makes sure everyone is on the same page. We also don't want users just throwing their money (data) into our vault (store) without proper protocols. Otherwise how do we know who the money belonged to or where it's supposed to go? Things would get confusing very quickly without a unified way to do things and a single place to store stuff. 
* The `REDUCER` always “talks” to the `STORE`. Just like the Cashier stays in sync with the Vault.

## Reducer works very similar to the method of an `array.reduce`.
 
  
```
let arr = [1,2,3,4,5]
let sum = arr.reduce((x,y) => x + y)
console.log(sum)  //15
```
   
### A simplified expression of Redux's reducer looks similar 

```
function createStore(reducer) {
    var state;
    var listeners = []

    function getState() {
        return state
    }
    
    function subscribe(listener) {
        listeners.push(listener)
        return unsubscribe() {
            var index = listeners.indexOf(listener)
            listeners.splice(index, 1)
        }
    }
    
    function dispatch(action) {
        state = reducer(state, action)
        listeners.forEach(listener => listener())
    }

    dispatch({})

    return { dispatch, subscribe, getState }
}
```

We notice that it looks very similar, with a few extra specifics for how we want it to operate. 

On with the Bank analogy. Our initial deposit, is similar to our `initialState`, it is accurate at the time we start our account or app, but the moment we change it the cashier will update it. Any transactions are tracked and updated accordingly because we have a specific set of protocols for how to get things in and out of our vault (state). We have to use a set procedure to keep everything uniform and makes sure our accounts and data are accurate and always up to date.
### Summary 
* Redux is a predictable state container for JavaScript apps.
* The createStore factory function from Redux is used to create a Redux STORE.
* The Reducer is the only mandatory argument passed into createStore()
* A REDUCER is just a function. A function that takes in two parameters. The first is the STATE of the app, and the other is an ACTION.
* A Reducer always returns the new stateof your application.
* The Initial State of your application, initialState is the second argument passed into the createStore function call.
* Store.getState() will return the current state of your application. Where Store is a valid Redux STORE.