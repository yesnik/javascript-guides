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

## CSS Modules

Create React App supports [CSS Modules](https://create-react-app.dev/docs/adding-a-css-modules-stylesheet) right out of the box since version 2.

You just have to create a file with the extension `.module.css`

For example, file `App.module.css`:

```css
.Button {
  padding: 10px;
}
```

Now we can use styles at `App.js`:

```jsx
import styles from './App.module.css';

<button className={styles.Button}>Send</button>
```
