# React setState

With react because props are READ ONLY, we instead pass data that is changing in our UI via state. React renders UI based upon state, if state changes so does the UI. This is keeping in line with single page app construction so that React can quickly, cough, react to changes.   
### setState() is the ONLY legitimate way to update the state after the initial setup.  
In order to use state, we first define it, then set it. An example is as follows  
```
import React, { Component } from 'react'

class Search extends Component {
  constructor(props) {
    super(props)

    state = {
      searchTerm: ''
    }
  }
}
``` 
Now that we have set an initial state, it's time to devise a way to update that state so our app can actually use the UI data to set the searchTerm. This is accomplished by using `setState();` .  
Like so  
```
setState({ searchTerm: event.target.value })
```
React uses a process called reconciliation, and unlike its Catholic counterpart it will not repent for its sins. Instead it will react to UI changes accordingly.  
The process looks something like this 
```
User inputs a searchTerm => 
setState is triggered upon change of state => 
reconciliation => 
Search is rendered with the new value
```
For further reading the REACT docs are very well formatted and easy to navigate.
[REACT Docs, state and lifecycle](https://reactjs.org/docs/state-and-lifecycle.html)

