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

```jsx
const Product = ({children}) => <div className="product">{children}</div>

<Product>
  <ProductInfo product={product} />
</Product>
```
--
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
