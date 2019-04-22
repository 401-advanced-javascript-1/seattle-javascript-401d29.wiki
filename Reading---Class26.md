React is a great framework for building interactive front end web applications. At a fundamental level, react apps are built on elements. These are what a user actually sees on the screen and are the smallest building blocks of a react application. The basic approach to rendering with React is to create a "root" DOM node. This can typically be a <div> tag with an id of "root". So you're root would look something like this:

- (<div id="root></div>)

Everything inside the root DOM node is controlled by the React DOM. To insert an element into the root DOM node, you must pass the element you want to render and the root node to the ReactDOM.render() function. The code should look something like this:

- (ReactDOM.render(elementYouWantToRender, document.getElementById('root'));)

It is important to remember that once an element is created, you can't change any of its children or its attributes. The element is representative of the state of the DOM at that point in time. The way to "change" an element is to update its state utilizing the same above listed function call (ReactDOM.render()). Once the update is passed, React will compare the element and its children to the previously existing state, and update what is needed.  By operating this way, we eliminate potential issues with the change of state over time, and can focus on what state is needed for each instance in time. 