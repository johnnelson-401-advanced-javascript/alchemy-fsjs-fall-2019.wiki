# Hooks

What are Hooks?  
* Hooks are functions that let you “hook into” React state and lifecycle features from function components. Hooks don’t work inside classes — they let you use React without classes.   

## useState and useEffect . 
Some of the simplest hooks are the useState method to tap into state, and the useEffect that works on side-effects ergo effects. It adds the ability to perform side effects outside of class component.  
``` 
import React, { useState, useEffect } from 'react';

function Example() {
  const [count, setCount] = useState(0);

  // Similar to componentDidMount and componentDidUpdate:
  useEffect(() => {
    // Update the document title using the browser API
    document.title = `You clicked ${count} times`;
  });

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```    
calling useEffect tells react to run your 'effect' after flushing out the changes to the DOM.