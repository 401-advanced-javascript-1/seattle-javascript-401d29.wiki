Event driven programming is a style of a programming which utilizes two main concepts:

- It makes use of call back functions tied to events
- A main loop which listens for all event triggers and calls specific handlers pending on the event

These are concepts we are already familiar as we've used event handlers on DOM elements such as buttons and form submits. Event driven programming adheres to the idea of object oriented programming - the idea that all functional behavior should be contained within the object that exhibits that behavior. We want to avoid having to manipulate code within that object and event driven programming allows us to do that. Now if we want to trigger methods within an object, we don't have to reach inside the object to do so. We can simply add an event listener that listens for emitted events from that object.

Node.js's EventEmitter is a prebuilt module which contains many useful built in methods for triggering and managing server side event handlers. The module enables access to the EventEmitter class which includes access to a variety of methods for tying objects to listener objects that can be emitted when a proper trigger happens. When the eventEmitter object emits an event, the functions tied to the event are all called synchronously. All these "listeners" attached to the event object are called in the order which they are attached. We can manipulate this behavior with EventEmitter's setImmediate() or nextTick() methods. Go explore the Node.js EventEmitter docs for a full list of all the methods available to handle your event driven application.

https://nodejs.org/api/events.html