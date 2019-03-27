## Express 4.0
***
* Router is like a mini express application. It provides us with routing APIs like .use, .get, .param, and route.

## Middleware
* Middleware functions are used to modify req and res objects.

function middleWare (req,res,next) ----> params
// do something to req
// res
next(); //Calls the next function

* Great image for middleware: https://www.tutorialspoint.com/expressjs/images/middleware_desc.jpg

