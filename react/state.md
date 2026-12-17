# Component State in React

- State is a way to store data that can change over time in a component
- Whenever a state is changed, it causes React to re-render the component and update it on the screen
- State variables are local to a component unless passed via props

```js
const [count, setCount] = useState(0);
```

- `useState` is a hook to manage state in functional components. It enables reactive state management.
- It provides a field and setter function
- Infers data types based on defined value. Example:
  ```js
  const [name, setName] = useState("Kenny");
  ```
- Hook only work inside components, not in any other file
- Always use the setter function, don't mutate state directly
- React will re-render the component. Example: `setCount(count + 1)` will re-render the component
- `count++` - no re-render

## Handling events

- Events use camelCase notation (`onClick`, `onChange`, `onSubmit`, `onMouseOver`)
- We pass a function reference to onClick, onChange, and other events.
  Event handlers must be passed as functions.
  

```jsx
function App() {
  const [name, setName] = React.useState("");

  const handleInputChange = (e: any) => {
    console.log(e.target.value);
    setName(e.target.value);
  }

  return (
      <>
        Name <input value={name} onChange={handleInputChange} />
      </>
   );
}
```

- React wraps browser events in `SyntheticEvent`
- It provides a consistent API across all browsers,
  so we don't get any issues using React in multiple browsers.
