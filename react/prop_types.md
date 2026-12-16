# Prop Types

Props usage practices:

- Props enable component reusability
- Always treat props as read-only
- Use PropTypes or TypeScript for type safety
- Set default props for robustness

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
