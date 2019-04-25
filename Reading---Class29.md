# React Lifecycle Methods Recap

## Component Lifecycle Overview
This is a detail of the lifestyle of each component of the application. The typical component lifecycle includes three stages: mounting, updating, and unmounting. A component is mounted, moves into an updating phase while it is a part of the virtual DOM, and is then unmounted upon removal from the virtual DOM. The methods available to each component during each lifecycle stage are an important aspect we need to consider.

### Mounting Phase Methods
- constructor: creates a new instance of the component
- render: returns the jsx and mounts to the DOM
- componentDidMount: asynchronous calls to DB, DOM manipulation

### Updating Phase Methods
- Triggered whenever a new state or props are updated
- shouldCompareUpdates: check for differences in state/props and determine if rerendering should occur
- componentDidUpdate: similar to componentDidMount, handle async calls and DOM manipulation

### Unmounting Phase Methods
- When components are removed from the DOM
- componentWillUnmount: runs right before removal and allows cleanup any lingering connections
 