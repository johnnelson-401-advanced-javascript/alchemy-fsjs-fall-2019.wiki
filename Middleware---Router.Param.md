# `router.param(name, callback)`

This method triggers a route where name is the name of the param and a callback function. While name is optional it is deprecated to use this method without it. 
The values of the callback function usually follow the pattern that we've seen with async and router functions a lot.  
* req, the request object.
* res, the response object.
* next, indicating the next middleware function. (also commonly used as an error catch)
* The value of the name parameter.
* The name of the parameter. 

These methods are deprecated as the use of Hooks becomes more common, however there are still some cases in which you may use middleware to help a router. 
* complex validation
* removing dependent documents (removing a user removes all his blogposts)
* asynchronous defaults
* asynchronous tasks that a certain action triggers

If a callback errors out mongoose will not execute subsequent calls, it will return/reject the promise.

## Calling next() multiple times is a no-op. If you call next() with an error err1 and then throw an error err2, mongoose will report err1.
Middleware is executed after the callback function, so we must be careful in how we set it up. We can use error handling middleware instead, which is designed to catch errors and continue running in sequence. An example from the Mongoose docs follows;  
```
var schema = new Schema({
  name: {
    type: String,
    // Will trigger a MongoError with code 11000 when
    // you save a duplicate
    unique: true
  }
});

// Handler **must** take 3 parameters: the error that occurred, the document
// in question, and the `next()` function
schema.post('save', function(error, doc, next) {
  if (error.name === 'MongoError' && error.code === 11000) {
    next(new Error('There was a duplicate key error'));
  } else {
    next();
  }
});

// Will trigger the `post('save')` error handler
Person.create([{ name: 'Axl Rose' }, { name: 'Axl Rose' }]);
```

By using this it allows us to catch a common error without a breakdown in our app if someone was to enter a duplicate name. The trick is the third parameter. We told our callback to expect an error, and set up a way to handle it. 