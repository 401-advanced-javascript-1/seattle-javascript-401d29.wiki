Mongoose is a program which can assist in modeling MongoDB objects for Node.js.  It has four types of middleware which are available to developers to use: document, model, aggregate, and query middleware.  

1. Document middleware - This middleware is supported for four functions (validate, save, remove, and init). All of these can be performed on various states of the input document.

2. Query middleware - This middleware supports a variety of functions which can manipulate and navigate various query objects. These actions include finding, deleting, updating, and modifying query objects (basically the RESTful actions get, put, post, delete).

3. Aggregate middleware - can be executed when exec() is called on an aggregate object. 

4. Model middleware - This is supported for currently only one function - insertMany. This is a shortcut for validating and inserting many documents into the MongoDB. It is a shortcut because it only sends one object with all the validated documents, versus one for each documents like the create() function.

The types of middleware can be further grouped into "pre middleware", which are executed one after another using next(). Second is "post middleware", which is executed after the hooked methods and pre middleware have completed. 