Based on the pros and cons of the different frameworks that I have mentioned on [this page](https://github.com/veerleprins/frontend-applications/wiki/Frameworks), I decided to start using React. But to work with React, it is important to understand how it works and how to write the code in React.

## What is JSX?
In React you can use the syntax **JSX**. *JSX* stands for **J**ava**S**cript **X**ML and looks like a combination of JavaScript and HTML ([Source](https://stackoverflow.com/questions/39461805/what-does-jsx-stand-for), [Source](https://reactjs.org/docs/introducing-jsx.html)):    

```JSX
const paragraph = <p>Hello, this is JSX.</p>;
```    

Now that we know what it is, the question of course is why you would use this. It is not a requirement to use within React, but it does ensure that you no longer have to worry about loose JavaScript and HTML files. It can also be used with *components*.

## What are components?
React is a framework based on **components**. According to [freecodecamp](https://www.freecodecamp.org/news/react-components-jsx-props-for-beginners/) *components* are independent, reusable pieces of code that can divide the User Interface into smaller parts. Examples of components are: navigations, articles, titles, buttons, etc.

You can write components in two ways: by using **functional components**(also known as Stateless components) or **class components** (also known as Stateful components). Both ways allow you to use JSX and inputs called 'props'. But the difference between functional and class components is in the *states* and *lifecycle methods* ([Source](https://reactjs.org/docs/components-and-props.html)). **Lifecycle methods** are a cycle of events that take place from the beginning of the component to the end of a component ([Source](https://programmingwithmosh.com/javascript/react-lifecycle-methods/#:~:text=What%20are%20React%20lifecycle%20methods,birth%2C%20growth%2C%20and%20death.)). I will explain this per type of component as the names of these methods differ for class and functional components.

### Class components
We tell React that it is a class component by putting the keyword 'class' followed by the name of the class component in capital letters:   

```javascript
class Welcome extends React.Component {
    return <h1>This is the title of the page</h1>;
}

ReactDOM.render(
  <Welcome/>,
  document.getElementById('root')
);
```

To make this class component reusable and dynamic by giving props, you can use the keyword **this** followed by the .props and the variable name:   

```javascript
class Welcome extends React.Component {
    return (
      <h1>This is the title of the page</h1>
      <p>This is your name: {this.props.name}</p>
      );
}

ReactDOM.render(
  <Welcome name="Isabella"/>,
  document.getElementById('root')
);
```
At the bottom when calling the class component the name "Isabella" is given. This would show us the following on the page:   

```
This is the title of the page
This is your name: Isabella
```

([Source](https://reactjs.org/docs/components-and-props.html))

#### Lifecycle methods in class components
The first lifecycle method we already encounter in the example from above is the **render()**. This method ensures that everything returned by the component can be rendered. In the example above, you can see that the render() method is used to call and render, among other things, the class component Welcome. Furthermore, the class components has other lifecycle methods such as **componentDidMount()**, **componentDidUpdate()** and **componentWillUnmount()**. We use these other lifecycle methods to, for example, update the component when a prop changes ([Source](https://programmingwithmosh.com/javascript/react-lifecycle-methods/#:~:text=What%20are%20React%20lifecycle%20methods,birth%2C%20growth%2C%20and%20death.), [Source](https://reactjs.org/docs/state-and-lifecycle.html)). This makes the class component reusable and self-contained.

#### States in class components
**States** can be used to make the component reusable and updating without calling it every second. A good example is the example from the React documentation where a clock class component is updated without having to call this component every second. To get this working you can use *this.useState()* within the lifecycle method: *constructor()*. In the constructor you assign the value to *this.state*.   

```javascript
class Welcome extends React.Component {
  constructor(props) {
    super(props);
    this.state = props.name;
  }

  render() {
    return (
      <div>
        <h1>Hello, world!</h1>
        <h2>Your name is {this.state}.</h2>
      </div>
    );
  }
}

ReactDOM.render(
  <Welcome name="Isabella"/>,
  document.getElementById('root')
);
```

#### Function components
Functional components are a bit different from class components. For example, you do not have to specify specifically that it is a functional component, because you actually write it exactly like a normal function, but with a capital letter at the beginning:    

```javascript
function App() {
  return (<h1>Hello Sarah</h1>);
}

ReactDOM.render(
  <App />,
  document.getElementById('root')
);
```
Furthermore, the keyword *this* is not used in functional components. Namely you can only put props.name, or even use the ES6 unpacking props way by only having name:

```javascript
function Welcome({name}) {
  return <h1>Hello {name}</h1>;
}

function App() {
  return <Welcome name={"Isabella"}/>
}

ReactDOM.render(
  <App />,
  document.getElementById('root')
);
```

#### Hooks
In *function components*, the state is slightly different. The idea still remains that you let the component update itself when necessary, but **hooks** are used here. The first hook that is important for changing a state is the *useState()* hook. The useState() hook is a function used to store the state in a variable and gives a function in which this state can be changed. This is similar to the this.setState() in the class clause, except that useState hook does not concatenate the old value and the new value ([Source](https://reactjs.org/docs/hooks-intro.html)).