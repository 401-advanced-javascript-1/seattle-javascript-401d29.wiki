# React Components
Components are the building block of a React application. They are at their core, functions which accept input and returns a React element. There are two ways to define React components: using functions and using classes. The differences between the two ways is discussed below.

### Functional Components
These components are declared the same way any JS function is declared. They take in input properties and return a React element to the DOM. These components can't make use of the setState() method because they do not extend from the React.Component. This means the component does not have its own state. The main advantage of a functional component is they are easy to read and test. 

### Class Components
These components are built like ES6 classes and extend from React.Component. Additionally, a render() method is defined within the class to return the created React element. Class components are used when the component state is required. Since it extends React.Component, it has access to the setState() method and additional methods which enable component manipulation.