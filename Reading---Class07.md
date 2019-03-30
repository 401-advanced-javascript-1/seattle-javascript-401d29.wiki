The express() Router is a basic express application that is purely created for routing purposes. Below are a few of the basic functions of the app:

//Create an instance of the router
const router = express.Router()

- router.use() - can be used to define router middleware. Any functionality will be applied to all instances of this Router. Be sure to place middleware calls in the order you would like them to be called as they will be invoked in order.

- router.param() - can call middleware for a certain route parameter. A route parameter can be defined by including a : before the path, i.e. /route/:param. Using the param you can create dynamic routing and functionality for your server.

- app.route() - is a shortcut to express router.  Using this, you can  define multiple requests on a route.

Although basic in nature, the Router express application can simplify a lot of router needs for an Express server.