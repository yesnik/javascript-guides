# Hooks in React

Hooks are a new addition in React 16.8. With the power of hooks function components are totally dynamic:

- we can handle states
- we can handle life cycle methods in a more cleaner way
- we don't have depend on a class components anymore
- we can just create and call hooks inside a functional component

Hooks were created to solve problems of class components:

- *Wrapper hell*. A situation in class components where our component tree becomes deeply nested and cluttered.
  Higher-Order Components (HOCs), Context Providers, and other wrappers - make it difficult to read, debug, maintain. With React hooks we don't need to wrap components anymore.
- complex lifecycle logic
- `this` keyword confusion

Higher Order Components:

- HOC is a function that takes a component as input and returns a new enhanced component
- Used to reuse component logic, like fetching data, access control, logging, etc.
- Utilized in class components for hooks like functionality.

Wrapper Hell example:

```jsx
export default withRouter(
  withTheme(
    withAuth(
      connect(mapStateToProps) (
        class MyCompoenent extends React.Component {
          // some logic
        ]
      )
    )
  )
);
```

Hooks solution:

```jsx
import { useTheme } from "./theme";
import { useAuth } from "./auth";
import { useSelector } from "react-redux";

function MyComponent() {
  const theme = useTheme();
  const auth = useAuth();
  const data = useSelector((state) => state.data);

  // some logic
}
```

Hooks let us compose logic cleanly inside components, reducing the need for deeply nested wrappers.

## useState

For state management.

```js
// src/App.js
import React, { useState } from 'react';
import './App.css';
import Person from './Person/Person';

const App = props => {
    const [ personsState, setPersonsState ] = useState({
        persons: [
            {name: 'Kenny', age: 18},
            {name: 'Leo', age: 28},
            {name: 'Jenny', age: 21},
        ]
    });

    const switchNameHandler = () => {
        setPersonsState({
            persons: [
                {name: 'Nickolas', age: 38},
                {name: 'Leo', age: 29},
                {name: 'Jenny', age: 21},
            ]
        });
    }

    return (
        <div className="App">
            <h1>Hello React!</h1>
            <button onClick={switchNameHandler}>Switch name</button>
            <Person name={personsState.persons[0].name} age={personsState.persons[0].age} />
        </div>
    );
}

export default App;
```

## useEffect

Data loading on mount.

## useContext

Centralized state management.

