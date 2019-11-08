#  JavaScript Inheritance

JavaScript is a very powerful language in that it has the ability to create and inherit from objects without classes and class inheritance.
* A delegate prototype is an object that serves as a base for another object. When you inherit from a delegate prototype, the new object gets a reference to the prototype.
* Method delegation can preserve memory resources because you only need one copy of each method to be shared by all instances.  
You can avoid property delegation by setting the prototype to `null` using `Object.create(null)`.  

```
const proto = {
  hello: function hello() {
    return `Hello, my name is ${ this.name }`;
  }
};

const george = Object.assign({}, proto, {name: 'George'});

const msg = george.hello();

console.log(msg); // Hello, my name is George
```

Here our proto function `hello()` uses its methods on new objects, like `george` without use having to define a class in order for it to inherit and know how to handle a new name. 

However Composition is a much better method that specifically says what our object can be.
* _"Class inheritance creates is-a relationships with restrictive taxonomies, all of which are eventually wrong for new use-cases. But it turns out, we usually employ inheritance for has-a, uses-a, or can-do relationships."_

Descriptors describe what properties are needed to create and use a new objet item. such as.  
* `methods` — A set of methods that will be added to the object’s delegate prototype.
* `properties` — A set of properties that will be added to new object instances by assignment.
* `initializers` — An array of functions that will run in sequence. Stamp details and arguments get passed to initializers.
* `staticProperties` — A set of static properties that will be copied by assignment to the stamp.

In summary, class-free objects and inheritance using prototypes, object composition via concatenation allow a much more controlled method while allowing the flexibility and scalability of JavaScript to be exploited. 
