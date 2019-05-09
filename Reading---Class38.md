# Hooks
Hooks are an addition to the latest version of React. They allow for the use of state without the requirement of a class. Functions are now able to access features by 'hooking' to the React state and lifecycle. In order to use a hook, you must run the following:

- import {useState} from 'react';  // Import useState
- const [time, setTime] = useState(initial value);  // Creates state item 'time' and a function for editing

With the above script, a {count} variable may be manipulated using the function setTime(desired function). This is an easy way to create variable instances in a component's local state. The method can be used multiple times in a single component as well, so you can create as many different types of state variables as needed. 