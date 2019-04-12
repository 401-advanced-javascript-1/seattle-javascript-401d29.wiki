Socket.io Namespace & Rooms

Socket.io provides developers with an option to namespace their sockets. This creates different endpoints/paths to  each given socket. This helps reduce the number of resource channels required and also enables separation between varying channels. The default namespace is defined on the path "/", however you can also setup a custom namespace using the io.of('NAMESPACE') command. 

Within each namespace, channels can be formed using the "join" command. The command for subscribing to a socket channel can be executed with socket.join("ROOM NAME") with the command to/in to emit to the room:

- io.to("ROOM NAME").emit("EVENT NAME")

It's easy to see how this module makes it really easy to run event driven applications. A free cheatsheet of commands can be found here: https://socket.io/docs/emit-cheatsheet/.