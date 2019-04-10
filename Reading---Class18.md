Sockets are a way for multiple applications/users to connect to the same server and create cross application communication. The server acts as sort of a middleman for communications using a type of event listener for socket activity. When events are emitted, the server can hear them, and execute specific commands or events which can be heard by other applications which are connected. A great tool for managing these cross application communications is Socket.io, which can be downloaded from the npm suite. A routine for simple initiation would go as follows:

1. Setup your server file, and connect it to a port. This can be achieved using socket.io or another server application.  With socket.io, run the following:

- const io = require('socket.io')(3000);

2. Then in your server file, you can listen for socket actions from connected sockets using:

- io.on('ACTION', callback());

3. Other applications can connect to the server using:

- const io = require('socket.io-client');
- const socket = io.connect('http://localhost:3000');

This sets up your socket-client which is used to connect to the server.

4. Once the client has been setup, it can emit events to the server using:

- socket.emit('ACTION', callback());

The server will "hear" the action called to it and can perform it's set callback when the action takes place.

This is a very simple setup, but the applications of this interconnectivity have huge potential for multiuser and multi application programs.
