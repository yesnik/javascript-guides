# Styles

- Inline Styles
- CSS Stylesheets (global CSS, importing CSS)
- CSS Modules: Local scope, benefits for larger projects

## Inline Styles

- Quick styling for dynamic values
- Great for conditionally changing styles (color based on state)
- Good for small components or one-off styles

```jsx
<div style={{
            border: "2px solid #111",
            borderRadius : "5px",
            padding: "16px",
            width: "350px",
            textAlign: "center",
            boxShadow: "0 3px 4px rgba(0,0,0,0.3)"
        }}>
  Info
</div>
```

Limitations:

- No support for CSS features `:hover`, `:focus`, nesting, animations
- No media queries
- Leads to less separation of concern
- Not useful for reusability purposes: it becomes messy in large apps

## CSS Stylesheets

### Global CSS

Styles apply globally across components. Good for reset styles, typography, and base layout.

Importing CSS:

```
import './App.css';
```

- We can import .css files directly into components or main the file
- It's useful for basic styling or when working with legacy projects

Cons:

- All styles are shared globally, which can cause conflicts. Only the variation of css-class which is last applied will be applied on your screen.
- Not scoped to components, which can lead to issues that is hard to debug. We have to be very careful that
  nobody ese is defining the same class name.

## CSS Modules

Create React App supports [CSS Modules](https://create-react-app.dev/docs/adding-a-css-modules-stylesheet) right out of the box since version 2.

Local Scope:

- Styles are scoped to individual components automatically
- It prevents name collisions using generated unique class names

You just have to create a file with the extension `.module.css`

For example, file `Button.module.css`:

```css
.Button {
  padding: 10px;
}
```

Now we can use styles at `App.js`:

```jsx
import styles from './Button.module.css';

<button className={styles.Button}>Send</button>
```

## Styled Components

[Styled components](https://github.com/styled-components/styled-components) allow to write CSS in Javascript using tagged template literals:

```tsx
import styled from 'styled-components';

const Button = styled.button`
  background: white;
  color: red;
`;
```

Pros:

- CSS in the same file as business logic. Everything is defined in one place
- Scoped styles. No need to worry about the collisions
- Dynamic styling via props
- Cleaner separation of concern compared to the inline styles

### Dynamic styling

Props can control styles dynamically

```tsx
const Button = styled.button`
    color: ${props => props.warning ? 'red' : 'black'}
`;
```

When you're receiving a prop in your style component, you should be using a dollar sign as a good practice.

File `src/components/GreetingCard.tsx`:

```tsx
import React from "react";
import styled from "styled-components";

type GreetingPropsType = {
  name: string;
  message?: string;
  highlighted?: boolean;
};

const Card = styled.div<{$highlighted?: boolean}>`
    border: 2px solid ${ ({$highlighted}) => ($highlighted ? 'yellow' : '#ccc') };
    padding: 20px;
    width: 300px;
`;

const Name = styled.h2`
  color: #2e7d11;
  margin-bottom: 15px;
`;

const Message = styled.p`
  font-size: 18px;
  color: orange;
`;

const GreetingCard: React.FC<GreetingPropsType> = ({ name, message, highlighted = false }) => {
  return <Card $highlighted={highlighted}>
    <Name>{name}</Name>
    <Message>{message}</Message>
  </Card>;
};

export default GreetingCard;
```

Usage at `App.tsx`:

```tsx
<GreetingCard 
  name="Kenny" 
  message="Welcome to styled component" 
  highlighted
/>
```
