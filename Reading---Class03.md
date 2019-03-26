Error first callbacks are an important part of the Node operating environment.  Many of the common file system module functions make use of the error first callback, so it's important to understand what they are and how they are used. When defining an error first callback, there are two main parts to consider:

1. The first argument for an error first argument references the error object. This argument is commonly declared as "err".
2. The second argument for the callback is for the response data to the fs call. This is the data that the given fs function will return if no error is encountered.

Example: 

  fs.writeFile(file, Buffer.from(contents), (err,data) => {
    if(err) { console.error(err); return; }
    fs.readFile(file, (err,data) => {
      if(err) { console.error(err); return; }
      console.log('After', data.toString());
    });

The above code shows a nested example of an error first callback.  The fs.writeFile function's third argument is reserved for the (err, data) => callback function.  If there is no "err" returned, it will continue onto the fs.readFile, which similary has an error first callback.  If no errors are encountered, the console.log will eventually be reached, and the data will be logged.