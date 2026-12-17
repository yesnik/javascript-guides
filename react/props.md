# Props

Props usage practices:

- Props enable component reusability
- Always treat props as read-only
- Use PropTypes or TypeScript for type safety
- Set default props for robustness

## Prop Types

File `src/components/Greetings.tsx`:

```js
import React from 'react';

type GreetingsPropTypes = {
    name: string;
    age?: number;
}

const Greetings: React.FC<GreetingsPropTypes> = ({ name, age }: any) => {
    return (
        <h1>Greetings {name}. You are {age} years old.</h1>
    );
}

export default Greetings;
```

Use this component at `src/App.tsx`:

```js
<Greetings name="Kenny" age={22} />

// Here we'll get an error: Property 'name' is missing in type '{ age: number; }' but required in type 'GreetingsPropTypes'.ts
<Greetings age={22} />
```

## Prop Drilling Problem

**Prop drilling problem** is a passing props through multiple layers of components even if intermediate components don't need the data.

Cons:

- Leads to tightly coupled and unmaintainable code
- Reduces component reusability
- Code becomes more prone to bugs
- Hard to trace data flow in some cases

Example - `SomeProps` is like a drill:

```          calls
[Component A]  -->  [Comp. B] --> [Comp. C]
                                 only component "C"
  SomeProps         SomeProps     requires SomeProps
```
It means that Comp. A has SomeProps that Comp. C requires.

Prop drilling is a problem which occurs due to this kind of hierarchy.

Problem: Parent and Child don't use product but still pass it down:

```jsx
const App = () => {
  const product = "Book";
  return <Parent product={product} />;
}

const Parent = ({ product }) => <Child product={product} />;
const Child = ({ product }) => <GrandChild product={product} />;
const GrandChild = ({ product }) => <h2>{product}</h2> />; // <-- Only this component needs product
```

### Solution 1: Component composition

- Design components become more flexible and self-contained
- Cleaner, flexible, no intermediate props

#### Javascript

```jsx
const Product = ({children}) => <div className="product">{children}</div>

<Product>
  <ProductInfo product={product} />
</Product>
```

#### Typescript

File `App.tsx`:

```tsx
function App() {
  const userName = "Kenny";

  return (
    <Parent>
      <GrandChild user={userName}></GrandChild>
    </Parent>
  );
}
```

File `components/Parent.tsx`:

```tsx
import React from 'react';
import Child from './Child';

const Parent = ({children}: {children: React.ReactNode}) => {
    return <Child>{children}</Child>
}

export default Parent;
```

File `components/GrandChild.tsx`:

```tsx
import React from 'react';

const GrandChild = ({user}: {user: string}) => {
    return (
        <h1>Welcome, {user}</h1>
    );
}

export default GrandChild;
```

You need to design your components so that whatever component require the props only it should receive it,
not everyone in the hierarchy.

### Solution 2: Context API

- Global / shared state (example: theme, user, auth)
- It allows to avoid passing props manually through all levels
- Use it for deeply shared data

#### Javascript

```jsx
const UserContext = React.createContext();

const App = () => {
    <UserContext.Provider value="Kenny">
        <Parent />
    </UserContext.Provider>
}
```

All the components listed under the user context provider will be able to receive the value of the user context.

Any component which is not in the hierarchy would not be able to use that value.

Accessing context:

- using `useContext` hook
- Clean, no intermediate layers, solves prop drilling

```jsx
const GrandChild = () => {
    const user = useContext(UserContext);
    return <h1>{user}</h1>
}
```

#### Typescript

File `src/context/UserContext.tsx`:

```tsx
import { createContext } from "react";

export const UserContext = createContext<string | null>(null);
```

File `src/App.tsx`:

```tsx
import { UserContext } from "./context/UserContext";

function App() {
  const userName = "Ivan";
  return (
    <UserContext.Provider value={userName}>
      <Parent />
    </ UserContext.Provider>
  );
}
```

File `src/components/Parent.tsx`:

```tsx
import React from 'react';
import Child from './Child';

const Parent = () => {
    return (
        <Child />
    );
}

export default Parent;
```

File `src/components/Child.tsx`:

```tsx
import React from 'react';
import GrandChild from './GrandChild';

const Child = () => {
    return (
        <GrandChild />
    );
}

export default Child;
```

File `src/components/GrandChild.tsx`:

```tsx
import React, { useContext } from 'react';
import { UserContext } from '../../context/UserContext';

const GrandChild = () => {
    const user = useContext(UserContext);

    return (
        <div>Welcome {user}</div>
    );
}

export default GrandChild;
```

### Solution 3: Redux / Zustand

App wide complex state.
