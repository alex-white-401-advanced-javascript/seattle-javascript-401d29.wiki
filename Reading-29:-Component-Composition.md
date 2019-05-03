# Component Composition

## These are the concepts you should know in React.js (after you learn the basics)
* https://medium.freecodecamp.org/these-are-the-concepts-you-should-know-in-react-js-after-you-learn-the-basics-ee1d2f4b8030

### 1. The Component Lifecycle
* The component lifecycle is exactly what it sounds like: it details the life of a component.
* A component can only be in one stage at a time. It starts with mounting and moves onto updating. It stays updating perpetually until it gets removed from the virtual DOM. Then it goes into the unmounting phase and gets removed from the DOM.

#### Mounting
* Since class-based components are classes, hence the name, the first method that runs is the constructor method. Typically, the constructor is where you would initialize component state.
* Now we come to the render method which returns your JSX. Now React “mounts” onto the DOM.
* Lastly, the componentDidMount method runs. Here is where you would do any asynchronous calls to databases or directly manipulate the DOM if you need. Just like that, our component is born.

#### Updating
* This phase is triggered every time state or props change. Like in mounting, getDerivedStateFromProps is called (but no constructor this time!).
* Next shouldComponentUpdate runs. Here you can compare old props/state with the new set of props/state. You can determine if your component should re-render or not by returning true or false. This can make your web app more efficient by cutting down on extra re-renders. If shouldComponentUpdate returns false, this update cycle ends.
* React then runs componentDidUpdate. Like componentDidMount you can use it to make any async calls or manipulate the DOM.

#### Unmounting
* The unmounting phase is that last stage of the component lifecycle. When you remove a component from the DOM, React runs componentWillUnmount right before it gets removed. You should use this method to clean up any open connections such as WebSockets or intervals.

### 2. Higher-Order Components
* You may have used higher-order components, or HOCs, already. React-Redux’s connect function, for example, is a function that returns a HOC.
* From the React docs: A higher-order component is a function that takes a component and returns a new component.
### 3. React State and setState()
### 4. React Context

## A quick intro to React’s props.children
* https://codeburst.io/a-quick-intro-to-reacts-props-children-cb3d2fce4891

### What even is ‘children’?
* The React docs say that you can use props.children on components that represent ‘generic boxes’ and that ‘don’t know their children ahead of time’. 
* My simple explanation of what this.props.children does is that it is used to display whatever you include between the opening and closing tags when invoking a component.

### A simple example
* Here’s an example of a stateless function that is used to create a component. Again, since this is a stateless function, there is no 'this' keyword so just use props.children

````
const Picture = (props) => {
  return (
    <div>
      <img src={props.src}/>
      {props.children}
    </div>
  )
}
````
This component contains an <img> that is receiving some props and then it is displaying {props.children}.
Whenever this component is invoked {props.children} will also be displayed and this is just a reference to what is between the opening and closing tags of the component.

````
//App.js
render () {
  return (
    <div className='container'>
      <Picture key={picture.id} src={picture.src}>
          //what is placed here is passed as props.children  
      </Picture>
    </div>
  )
}
````
Instead of invoking the component with a self-closing tag <Picture /> if you invoke it will full opening and closing tags <Picture> </Picture> you can then place more code between it.

This de-couples the <Picture> component from its content and makes it more reusable.
