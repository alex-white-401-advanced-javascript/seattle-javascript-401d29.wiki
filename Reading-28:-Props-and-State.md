# Props and State

## Understanding React `setState`
* https://css-tricks.com/understanding-react-setstate/
* React components can, and often do, have state. 

### Workings of `setState()`
* setState() is the only legitimate way to update state after the initial state setup.

### When working with setState(), these are the major things you should know:
* Update to a component state should be done using setState()
* You can pass an object or a function to setState()
* Pass a function when you can to update state multiple times
* Do not depend on this.state immediately after calling setState() and make use of the updater function instead.

## Functional vs Class-Components in React
* https://medium.com/@Zwenza/functional-vs-class-components-in-react-231e3fbd7108

### Functional Component
````
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}
````
* Because a functional component is just a plain JavaScript function, you cannot use setState() in your component.
* If you need a state in your component you will either need to create a class component or you lift the state up to the parent component and pass it down the functional component via props.
#### So why should I use functional components at all?
* Functional component are much easier to read and test because they are plain JavaScript functions without state or lifecycle-hooks
* You end up with less code
* They help you to use best practices.

### Class Component
* ES6
````
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
````

## Handling Events
* https://reactjs.org/docs/handling-events.html
### Handling events with React elements is very similar to handling events on DOM elements. There are some syntactic differences:
* React events are named using camelCase, rather than lowercase.
* With JSX you pass a function as the event handler, rather than a string.

#### HTML
````
<button onclick="activateLasers()">
  Activate Lasers
</button>
````

#### React
````
<button onClick={activateLasers}>
  Activate Lasers
</button>
````

## Forms
* https://reactjs.org/docs/forms.html
* In HTML, form elements such as <input>, <textarea>, and <select> typically maintain their own state and update it based on user input. In React, mutable state is typically kept in the state property of components, and only updated with setState().
* We can combine the two by making the React state be the “single source of truth”. Then the React component that renders a form also controls what happens in that form on subsequent user input. An input form element whose value is controlled by React in this way is called a “controlled component”.
