# Redux
The documentation for Redux describes the framework as "a predictable state container for Javascript apps". The most important Redux actors are:

- Redux Store: this maintains the state of the application. A great approach to your Redux applications is to have ONE application state object managed by ONE store. This simplifies the ability to manage your app state.

- Action: in order to change state, actions are emitted. These are simply objects which contain information relevant to the state. A "type" field is required which should describe the action being performed. State is read-only and the only way to change it is to emit an action.

- Reducer: the reducer is where the action is reported. The process of reporting the action to the reducer is called "dispatching" an action. The reducer knows the global state of the application and knows how to use the action to update and return a new state. Pure reducers must be written to specify how the state tree is transformed by actions.
