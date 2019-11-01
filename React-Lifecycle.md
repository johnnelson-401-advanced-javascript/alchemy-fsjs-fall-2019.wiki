# The React Lifecycle

React does exactly what its name says, it reacts to changes in the UI and responds accordingly. How it does is should seem familiar because its similar to an event loop, but it has it's own nuances. Hence it having the name lifecycle. This interactive link allows you see the Docs for each stage as needed and is SUPER helpful.  
[React Lifecycle Methods Diagram](http://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/)   
![ReactLifeCycle](https://cdn-media-1.freecodecamp.org/images/1*U13Mlxz_ktcajaeJCyYkwg.png)  
The Constructor is only used during the Mounting phase, where React compiles and builds out each component. After React has the model for each piece, it looks at the state from props, and fills in the appropriate data. Then it Renders and React will update the DOM and refs. Then that triggers our lovely componentDidMount();

After it mounts, React immediately goes into the update phase. If props have changed in anyway, it triggers the shouldComponentUpdate() method. Then renders again, updates the DOM and refs, then triggers componentDidUpdate(). Then React unMounts anything that needs to be removed from the DOM, and cycles back through.  
React does this all in microseconds over and over. This cycle is what gives it such a quick response and why building massively scaled projects is easily achievable. It is the key to React's functionality. 