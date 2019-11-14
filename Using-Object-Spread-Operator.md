# Object Spread Operator . 

In the following example, the spread operator `...Object` is used to fill in the object and iterate over each of the fields. 

```
function todoApp(state = initialState, action) {
  switch (action.type) {
    case SET_VISIBILITY_FILTER:
      return { ...state, visibilityFilter: action.filter }
    default:
      return state
```

In the example, it is used to iterate the other properties in `state`, and only change the `visibilityFilter` property. As this is a reducer it will merely say how to change state so filling in every other detail of state is uncalled for, instead the spread operator will return the rest of state just the way it is, while allowing specified arguments that follow to be made.  It can allow us to take a fairly specific statement about and object,
  
```
return getAddedIds(state.cart).map(id =>
  Object.assign({}, getProduct(state.products, id), {
    quantity: getQuantity(state.cart, id)
  })
)
```

And instead of having to use the `Object.assign` function, we can iterate over the entire state, and merely make changes to the quantity, leaving the rest unchanged and therefore unaffected in our app. 
```
return getAddedIds(state.cart).map(id => ({
  ...getProduct(state.products, id),
  quantity: getQuantity(state.cart, id)
}))
```

This plays well into the strength of React and Redux in that we no longer have to declare the data that needs to stay the same, merely we can specifically call the fields we want while allowing the rest to be unaffected by this action.