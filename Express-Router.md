# Express Routers

Routing is how our server responds to application requests. Using a REST server we set specific endpoints that our server uses to get or send data. We define what our routes will do using Methods. `GET` and `POST` are the most common. We can also `PUT` to update something, or `DELETE` to delete something, if we define routes for doing so. 

```
// GET method route
app.get('/', function (req, res) {
  res.send('GET request to the homepage')
})

// POST method route
app.post('/', function (req, res) {
  res.send('POST request to the homepage')
})
```
## Paths
We can set up different methods to talk to our server, but we can also set up specific paths for sending data back. Each path will have its specific Methods.  
Paths can also be set up to be Regular Expressions.

```
app.get('/', function (req, res) {
  res.send('root')
})
```
We could also set up an `app.get('/<any path we want> ')` and have it direct to wherever we designate, including a RegEx like 
```
app.get(/a/, function (req, res) {
  res.send('/a/')
})
```

## Router also allows us to set up specific paths based off params in the URL.
We can set up searches and other methods to send request data through the URL directly for our server to respond accordingly.

```
// server.js

...

// we'll create our routes here

// get an instance of router
var router = express.Router();

...

// route with parameters (http://localhost:8080/hello/:name)
router.get('/hello/:name', function(req, res) {
    res.send('hello ' + req.params.name + '!');
});

// apply the routes to our application
app.use('/', router);
```

In this example it would allow us to put the user name into the url `/hello/<UserName>` 

