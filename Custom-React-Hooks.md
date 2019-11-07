# React Hooks 
Hooks are Functions, any function can be made into a Hook with React. The `useEffect` is a common method that makes it much cleaner than using a series of messy `componentDidMount` or `componentDidUpdate`. An example is 
```
    useEffect(() => {
      console.log("Subscribe to Something);
      return function cleanup() {
        console.log("Unsubscribe to Something);
      };
    });
```
  We could replace the `console.log()` with actual functions. The effect above will run on every render more than one time. React cleans up effects from the previous render before running the effects of the next render, and this should be noted.  
  Custom Hooks are JavaScript functions whose names are prefixed with the word `use`. A custom Hook is a normal function but we hold them to a different standard. By adding the word use to the beginning, it lets us know that this function follows the rules of Hooks.

```
    import React, { Component, useState, useEffect } from 'react';

    const useDocumentTitle = title => {
      useEffect(() => {
        document.title = title;
      }, [title])
    }

    function Counter() {
      const [count, setCount] = useState(0);
      const incrementCount = () => setCount(count + 1);
      useDocumentTitle(`You clicked ${count} times`);
      // useEffect(() => {
      //   document.title = `You clicked ${count} times`
      // });

      return (
        <div>
          <p>You clicked {count} times</p>
          <button onClick={incrementCount}>Click me</button>
        </div>
      )
    }

    export default Counter;
```
  The commented out code above is the old method and we can see where the hook `useDocumentTitle` is used instead.

The shorthand version is that hooks allow us to avoid the nested layers of hell with high-order functions and long lists of props that have to be handed through chains of components.