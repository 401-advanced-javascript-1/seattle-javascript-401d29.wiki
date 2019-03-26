HTTP is a stateless protocol which enables communication between client requests and server/host responses. The HTTP request is initiated by the client, through the browser, and the host addresses the request through an HTTP response message. The request requires 2 pieces of information - the URL and an action. The URL, which stands for "uniform resource locator", indicates the requested host, port and resource path. Actions that the client can request are made up of 4 verbs:

- GET - gather existing data resources
- PUT - update existing resources
- POST - create new resources
- DELETE - destroy existing resources

Using URL's and one of the (4) actions, a client can initiate a request to any available server. 

One a request has been initiated, the server can respond with a status code and message. The status code is used to tell the client how to interpret the response. Status codes fall into 5 categories:

- 1XX - Informational messages
- 2XX - Successfully processed request
- 3XX - Client must take additional action and redirect
- 4XX - Client side error 
- 5XX - Server side error

Using these fundamental 3 pieces of information, any request/response pair can be interpreted and handled by the HTTP protocol.
