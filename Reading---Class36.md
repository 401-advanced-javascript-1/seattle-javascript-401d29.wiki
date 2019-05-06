# React Context
The main advantage of context is that it allows us to pass data throughout a component tree without having to pass props manually at every level. A typical React application passes data top down/child to parent. This can get cumbersome when you are passing props that are required by many or all components of the application. This is where context can alleviate some repetition.

An ideal use situation for context is when certain pieces of data need to be global. Although this is very useful when data is needed by components are multiple nesting levels, context does have a tendency to make component reuse more difficult. Component composition may be a better alternative if you want to avoid passing some props through multiple component levels. Context can be implemented as follows:

## React.createContext()
This creates a context object. When a component is rendered that subscribes to the context object, it will match context to the closest matching Provider in the tree.

## Context.Provider
The provider is a part of the context object. It allows consuming components to subscribe to context changes. It accepts a value which is passed down to all descendants of the provider. The provider can override values nested deeper within the tree. All descendants will rerender when the provider's value changes. 

## Class.contextType
This property on a class can be assigned a Context object which lets you consume the nearest context type using this.context. 

## Context.Consumer
This allows you to subscribe to a context within a functional component. The value argument will be the value prop of the closest provider for this context above the tree.