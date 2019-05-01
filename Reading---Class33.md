# Asynchronous Actions and Redux Thunk
Redux Thunk is a piece of middleware that lets you call action creators which return a function instead of an action object. The function has access to the dispatch method which enables it to dispatch synchronous actions once the async operations have completed.

The most common use case of the Thunk middleware is to asynchronously communicate with an external API. Here's how you can setup Thunk for your application:

- install redux-thunk
- apply the middleware when creating your store
 - import { createStore, applyMiddleware} from 'redux'
- import { Provider } from 'react-redux'
- wrap your App in the imported Provider

Now actions can be dispatched which follow the lifecycle of an API request.
