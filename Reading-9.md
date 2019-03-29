# Reading: API Server

## Router
* A router object is an isolated instance of middleware and routes
* Capable only of performing middleware and routing functions
### Methods
1. router.all(path, [callback, ...] callback)
* This method is just like the router.METHOD() methods, except that it matches all HTTP methods (verbs)
2. router.METHOD(path, [callback, ...] callback)
* The router.METHOD() methods provide the routing functionality in Express, where METHOD is one of the HTTP methods
3. router.param(name, callback)
* Adds callback triggers to route parameters, where `name` is the name of the parameter and callback is the callback function
4. router.route(path)
* Returns an instance of a single route which you can then use to handle HTTP verbs with optional middleware. Use router.route() to avoid duplicate route naming and thus typing errors.
5. router.use([path], [function, ...] function)
* Uses the specified middleware function or functions, with optional mount path `path`, that defaults to “/”.
This method is similar to app.use()

## Types of Middleware
* Mongoose has 4 types of middleware: document middleware, model middleware, aggregate middleware, and query middleware. 
1. Document middleware is supported for the following document functions
* validate
* save
* remove
* init (note: init hooks are synchronous)

2. Model middleware is supported for the following model functions
* insertMany

3. Aggregate middleware is for MyModel.aggregate(). Aggregate middleware executes when you call exec() on an aggregate object
* aggregate

4. Query middleware is supported for the following Model and Query functions
* count
* deleteMany
* deleteOne
* find
* findOne
* findOneAndDelete
* findOneAndRemove
* findOneAndUpdate
* remove
* update
* updateOne
* updateMany