#  JSX
JSX is a Syntax Extension to JavaScript. It looks like a template expression but "**comes with the full power of JavaScript.**"  

`const element = <h1>Hello, world!</h1>;`


JSX produces react `elements` that react uses to separate the concerns of varied components.

It functions a lot like our "Marty-ware" version of components that used vanilla JS to render DOM. Here is an example from our groups Whiskepedia.  

```function htmlToDOM(html) {```
    ```const template = document.createElement('template');```
    ```template.innerHTML = html;```
    ```const content = template.content;```

    ```if(content.children.length > 1) {```
        ```throw new Error('html needs to have single parent element');```
    ```}```
    
    ```const firstElementChild = content.firstElementChild;```
    ```return firstElementChild;```
```}```

```export default htmlToDOM;```


React is a library that handles a lot of the bulk work for us. It it a prebuilt library that handles creating components as React Elements, much like we created components for Whiskepedia.


```
class Component {
    constructor(props) {
        this.props = props || {};
        this.state = {};
    }

    onRender(/*dom*/) {
        // no-op
    }

    renderDOM() {
        const html = this.renderHTML();
        if(typeof(html) !== 'string') {
            throw new Error(`Component "${this.constructor.name}" needs to return an html string from renderHTML`);
        }

        const dom = htmlToDOM(html);

        // remember the root Element for later for replacing or removing
        this.rootElement = dom;
        // call onRender to allow components to do additional work
        this.onRender(dom);

        // return to the caller
        return dom;
    }

    renderHTML() {
        throw new Error(`Component "${this.constructor.name}" needs to implement renderHTML`);
    }

    update(props) {
        props = props || {};
        // update the props:
        Object.assign(this.props, props);

        const oldRoot = this.rootElement;

        if(!oldRoot) {
            throw new Error(`"update()" was called on Component "${this.constructor.name}", but no prior render has happened. Be sure to call ".renderDOM()" before using ".update()"`);
        }

        const newDOM = this.renderDOM();
        oldRoot.replaceWith(newDOM);
    }
}

export default Component; 
```

  ##  React makes it simple. 
 
We want to renderDOM without having to create all that, instead we can use JS to control it much more directly and use built in checks along the way.  
To render DOM with react, we call `ReactDOM.render();`   

```const element = <h1>Hello, world</h1>;
ReactDOM.render(element, document.getElementById('root'));```
  That will create our h1 element and render it. Now we know why Marty used the root on his index.html page. 
### Here is how the last example on our readings worked. Very simple demo of React using JavaScript to only update what has changed without us having to write event listeners for every single element.  
```function tick() {
  const element = (
    <div>
      <h1>Hello, world!</h1>
      <h2>It is {new Date().toLocaleTimeString()}.</h2>
    </div>
  );
  // highlight-next-line
  ReactDOM.render(element, document.getElementById('root'));
}

setInterval(tick, 1000);
```  
React will update the time for us as it changes. 