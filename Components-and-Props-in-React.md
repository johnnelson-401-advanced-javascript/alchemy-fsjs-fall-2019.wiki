# Components and Props  
Components break down the UI into small easy to work with pieces. The strength of this is it allows our browser to run single page apps and refresh only the components that have a change on them. This is how we browse social media without the entire page refreshing every time a user interacts with it, instead only the components that need to be changed are updated. (This change is a change of State, but we will get to that later.)  

Two examples of how to create a component in JavaScript are by creating a function, or a class. Here are examples of Function and Class being used to create a similar component.
  
  Function Example.  
```
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}
```
  
Class example  
```
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```

Classes have their own unique rules that get a little more complicated, functions are a little more concise.  
Components are created in React using JSX, see [Intro to React (JSX)](https://github.com/johnnelson-401-advanced-javascript/alchemy-fsjs-fall-2019/wiki/Intro-to-React) for more info on JSX.
The easiest part of using functions in react is we can pass our props (properties) into our function. However, 
### props are READ ONLY
Meaning we can not write info or modify the props in a component. Instead they are passed into each component from our App.  
The hard rule of React is 
### All React components must act like pure functions with respect to their props.
There is a way to still allow to read **and** write data but that will be done with the exciting world of State.
