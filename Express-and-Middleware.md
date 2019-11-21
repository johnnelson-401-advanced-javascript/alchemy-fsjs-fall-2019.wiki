#  Express and Middleware

### What is Middleware?
It is an intermediate step before a Route is hit using our Express server. A common example is `ensureAuth()`.
Middleware is a lot of what express does, it is a chain of functions that handle an object with `req, res, next`.
Request, Response, and a Next; the res usually carries what is being requested and by who, this object will also have a myriad of other properties attached to it like headers and tokens that are applied by. . . Middleware! Express is really just a matter of routing the req and res, and handling errors with the next. This also allows our App and Server to not crash any time something errors out, instead it will have the ability to Handle them using appropriate middleware. 

```
app.use('/mySecurePath', ensureAuth())
```

How exactly ensureAuth works in this case is of no consequence, if it was tested, this is how to implement it, but I know we all hate docs with that for an answer, so an actual example of an `ensureAuth()` middleware we used in our Whiskepedia, is as follows. 
```
const jwt = require('./jwt');

module.exports = function checkAuth(req, res, next) {
    const token = req.get('Authorization');
    if(!token) {
        res.status(401).json({ error: 'no authorization found' });
        return;
    }

    let payload = null;
    try {
        payload = jwt.verify(token);
    }
    catch(err) {
        // this code runs with verify fails
        res.status(401).json({ error: 'invalid token' });
        return;
    }

    req.userId = payload.id;
    next();
};
```

This function, `checkAuth` runs over any request that comes through a path that calls it, and ensures that the request is carrying the proper credentials. In this case, a JSON Web Token, `jwt`


There is also a cookie-parser that is used to carry tokens on user cookies that looks like 
```
var cookieParser = require('cookie-parser');
app.use(cookieParser())
```
This version does require an NPM package.

## Order Matters
The order in which we sent our requests to middleware matters. Another example from Whiskepedia is where we implemented our API calls on our server. This was before we learned smoother ways to route so don't judge.

```
 // everything that starts with "/api" below here requires an auth token!
app.use('/api', ensureAuth);

// User Favorites       
app.get('/api/me/favorites', (req, res) => {
```

For this everything below the `line app.use('/api', ensureAuth);` an auth token was checked for if the request used the `/api` route.

### per the TLDR Dev Notes, 

* Middleware is the most powerful feature other than the routing. That’s what Expressjs mostly is, the middleware and the routing.

* Express uses middleware to modify and inspect the incoming requests. From parsing URLs to handling auth, middleware makes this easy. You can think of middleware as thirdy party plugins.

* Express can also be a static web server. Makes it super simple.