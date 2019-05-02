# Breakdown of React CRUD Components

## index.js
Injects your React App components into the root of your index.html file

## actions.js
Define objects which contain your action words required for CRUD operations such as POST/PUT. Timestamps may also be included. Actions are dispatched by action creators to give the reducers instructions on what to do.

## reducer.js
Manages the state of the store and takes actions to manipulate the state of the store as required.

## configureStore
This is configured in the stores index.js file. The createStore function is imported from Redux and used with parameter inputs to create a new store instance.

## components
All the building block modules of your application. Using redux, these can access only the parts of states which they are required to have knowledge of.