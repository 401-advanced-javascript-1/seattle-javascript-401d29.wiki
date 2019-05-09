# Socket.io and React
There are a variety of applications which will benefit from responses which are initiated by the server. For example, chat apps, games, and trading are certain types of applications in which you don't want to wait for a client request before sending a response. The response needs to be sent real time, based on the current state of the app which can be manipulated/changed outside of the client's control. Here's where sockets come to the rescue.

After importing socket.io and socket.io-client you can build out socket type functions in your server and client files. Event listeners/emitters can be setup which enable the server to handle events emitted from various clients. Importing into a React component is similar to any other type of imported function:

- import {someFunction} from './directory/file.js'

This function can now be used within your component constructor to modify and update state, which can then be fed into the render function. Now you have access to real time state changes using socket.io!