Streaming data is a common practice that most of us have heard of. The concept of it is that we are pushing a lot of data, but not all data is needed at once for the desired end result. In this case, the large data set is slowly being broken down into chunks and moved. Kind of like disassembling and reassembling furniture when you move apartments. During this moving process, files are converted to binary data, which can be read and edited with buffers.

Buffers are an important aspect of Node.js which are used to work with sets of binary data. We can think of buffers as data states where we, as developers, can interact with the data being streamed.  Some simple buffer methods include:

Buffer.alloc() = enables creation of a new buffer w/ size, fill, and encoding.
Buffer.concat() = allows joining buffers together
Buffer.length() = returns buffer length
Buffer.fromString() = create a buffer from an input string

These are just a few of the many built in methods we have with node. You can find plenty more at: https://nodejs.org/en/.
