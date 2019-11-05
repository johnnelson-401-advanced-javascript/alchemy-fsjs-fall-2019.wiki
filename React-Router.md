# React Routers
Routers in react function differently than servers or api routers, as they are controlling a single page app. So you may not want the entire page to reload, in fact you probably don't. Instead we just want the components we are interacting with to update like a detailed view or to perform a new query without reloading our entire app.

React Routes break down the route into a RegEx string and compare it by the following parameters:  
```  
url	the matched part of the current location’s pathname
path	the route's path
isExact	path === pathname
params	an object containing values from the pathname that were captured by path-to-regexp
```  
  
For the example of a Team website, our reading used the following routes 
``` 
/	          the homepage
/roster	          the team’s roster
/roster/:number	  a profile for a player, using the player’s number
/schedule	  the team’s schedule of games
```  
To declare these routes in JavaScript it looks like 
```
<Switch>
  <Route exact path='/' component={Home}/>
  {/* both /roster and /roster/:number begin with /roster */}
  <Route path='/roster' component={Roster}/>
  <Route path='/roster/:number' component={Player}/>
  <Route path='/schedule' component={Schedule}/>
</Switch>
```

  
We Lay out the `exact path` for the home page so that it won't match EVERY other url beginning with a `/` .  
This way if a user goes to ourwebpage.com/ it takes them to the home, but if they go to `/roster` it will show the entire roster, unless they follow it with a Number, like `/roster/24`, then that would take them to the individual players page that would have a detailed view on player number 24.  

### Path Params

We can use params to capture a part of the URL path in order to make API calls like the example given where we use the path params to capture the player value and call the API to get the detailed info.
```
// an API that returns a player object
import PlayerAPI from './PlayerAPI'
function Player(props) {
  const player = PlayerAPI.get(
    parseInt(props.match.params.number, 10)
  )
  if (!player) {
    return <div>Sorry, but the player was not found</div>
  }
  return (
    <div>
      <h1>{player.name} (#{player.number})</h1>
      <h2>{player.position}</h2>
    </div>
  );
}
```
Using the path.params allows us to set the search value into props and use it to call upon our API. 