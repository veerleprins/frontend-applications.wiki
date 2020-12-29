Based on the pros and cons of the different frameworks that I have mentioned on [this page](https://github.com/veerleprins/frontend-applications/wiki/Frameworks), I decided to start using React. But to use React, it is important to know how React is constructed and which code can be used.    

## What is React?
React is a library based on **components**. According to [freecodecamp](https://www.freecodecamp.org/news/react-components-jsx-props-for-beginners/) *components* are independent, reusable pieces of code that can divide the **User Interface** into smaller parts. These '*smaller parts*' are for example paragraphs, articles, buttons or headings.    

## How to write components?
Within React we can code a component in two ways: Using **functional components** (also known as Stateless components) or **class components** (also known as Stateful components). Both types of components do have a number of points that correspond. For example, both include:
* A name of the component with a capital letter.
* Curly braces in which the code is written.
* Props (this is the abbreviation for *properties*) that are included.

But the way we tell React which one to use differs. But before we can look at the code structure of these specific components, it is important to know what **JSX** is. 

### JSX
*JSX* stands for **J**ava**S**cript **X**ML and looks like a combination of JavaScript and HTML ([Source](https://stackoverflow.com/questions/39461805/what-does-jsx-stand-for), [Source](https://reactjs.org/docs/introducing-jsx.html)) :      

```JSX
const paragraph = <p> Hello there, this is JSX! </p>;
const button = <button> This is a button. </button>;
```

We use JSX to create the elements on the User Interface and inject javascript values so that our components can become dynamic. Although JSX does not necessarily have to be used within React, I will work with it myself and will also use it in the examples below. JSX also ensures that you no longer have to worry about loose JavaScript and HTML files.

### Class components
The structure of a *class component* starts with indicating to React that it is a class component. We do this by putting the keyword '*class*' before the name of the component. We also put '*extends React.Component*' between the name of the component and the curly braces:    

```javascript
class App extends React.Component {
  render () { 
    return <h1>This is the title of the page!</h1>;
  }
}
```    

We can make this class component dynamic and reusable by providing props. We do this by using the keyword '**this**' followed by '*.props.*' and the variable name we want to display:    

```javascript
class App extends React.Component {
  render () { 
    return <h1>This is the title of the page! Your name is: { this.props.name }</h1>;
  }
}
```   

([Source](https://reactjs.org/docs/components-and-props.html))

### Functional components
Compared to class components, it is easier to tell React that we want to use a functional component. We do this by writing the functional component like a normal function: We do this by putting the keyword '*function*' before the name of the component. Behind the name of the component there are brackets where, just like with a normal function, variables can be added:    

```javascript
function App () {
  return <h1>This is the title of the page!</h1>
}
```
Or in the ES6 way:    

```javascript
const App = () => {
  return <h1>This is the title of the page!</h1>
}
```    

We can make this functional component dynamic and reusable by providing props. We do this by adding props in the brackets:    

```javascript
function App (props) {
  return <h1>This is the title of the page! Your name is: { props.name }</h1>
}
```
Or in the ES6 way in which the properties are extracted:  

```javascript
const App = ({ name }) => {
  return <h1>This is the title of the page! Your name is: { name }</h1>
}
```  

## What are Lifecycle methods?
**Lifecycle methods** are a cycle of events that take place from the beginning of the component to the end of a component ([Source](https://programmingwithmosh.com/javascript/react-lifecycle-methods/#:~:text=What%20are%20React%20lifecycle%20methods,birth%2C%20growth%2C%20and%20death.)). First, lifecycle methods could only be used using the class components. But since React version 16.8, we can also access lifecycle methods through **hooks** when we write functional components([Source](https://stackoverflow.com/questions/44506207/reactjs-lifecycle-method-inside-a-function-component)). First I will explain how lifecycle methods work within class components and then explain that hooks 'hook' into the lifecycle methods within the functional components.

### Lifecycle methods within classes
#### render()
Several standard life cycle methods are known in React classes. The most important and only required life cycle method is: **render()**. This method ensures that all elements are *rendered* to the User Interface. This is also where JSX is written in the code ([Source](https://medium.com/how-to-react/react-life-cycle-methods-with-examples-2bdb7465332b)):    
```javascript
class Title extends React.Component {
  render {
    return (
        <h1>Welcome to the page</h1>
    )
  }
}
```    

#### constructor()
There is also the **constructor()**. This method is called once when the component is started. In the constructor you use *'state'* which is an object in which values from the props are stored. States can be used to make the component reusable and updating without calling it every second. We create this state object by equating ```this.state``` with an object in which values are stored ([Source](https://medium.com/how-to-react/react-life-cycle-methods-with-examples-2bdb7465332b)):
```javascript
class Title extends React.Component {
  constructor (props) {
    super(props)
    this.state = {
      name: "Isabelle"
    }
  }
  render {
    return (
        <h1>Welcome to the page, { this.state.name }</h1>
    )
  }
}
```

#### componentDidMount(), componentDidUpdate() and componentWillUnmount()
Then there are the most commonly used life cycle methods:
**componentDidMount()**, **componentDidUpdate()** and **componentWillUnmount()** ([Source](https://medium.com/better-programming/react-component-lifecycle-methods-with-react-hooks-efcd04987805)).
```javascript
class Title extends React.Component {
  constructor (props) {
    super(props)
    this.state = {
      name: "Isabelle"
    }
  }

  componentDidMount() {
  }

  componentDidUpdate() {
  }

  componentWillUnmount() {
  }
  
  render {
    return (
        <h1>Welcome to the page, { this.state.name }</h1>
    )
  }
}
```


### Hooks within functional components
As I mentioned, since version 16.8 we can 'hook' into the lifecycle methods in functional components by using **hooks**. According to React's documentation, hooks are:
*"Functions within functional components that allow you to 'hook into' React's status and life-cycle methods."* ([Source](https://reactjs.org/docs/hooks-overview.html)). For this reason, hooks can only be used within functional components.    

Like the original lifecycle methods, there are a number of fixed hooks available in React, but you can also write your own. The built-in hooks are: **useState()** and **useEffect()**. I will briefly explain what *useEffect()* and *useState()* are.

#### useState()


#### useEffect()


## Which type of component am I going to use?






<!-- #### Lifecycle methods in class components
The first lifecycle method we already encounter in the example from above is the **render()**. This method ensures that everything returned by the component can be rendered. In the example above, you can see that the render() method is used to call and render, among other things, the class component App. Furthermore, the class components has other lifecycle methods such as **componentDidMount()**, **componentDidUpdate()** and **componentWillUnmount()**. We use these other lifecycle methods to, for example, update the component when a prop changes ([Source](https://programmingwithmosh.com/javascript/react-lifecycle-methods/#:~:text=What%20are%20React%20lifecycle%20methods,birth%2C%20growth%2C%20and%20death.), [Source](https://reactjs.org/docs/state-and-lifecycle.html)). This makes the class component reusable and self-contained. -->




<!-- In *function components*, the state is slightly different. The idea still remains that you let the component update itself when necessary, but **hooks** are used here. The first hook that is important for changing a state is the *useState()* hook. The useState() hook is a function used to store the state in a variable and gives a function in which this state can be changed. This is similar to the this.setState() in the class clause, except that useState hook does not concatenate the old value and the new value ([Source](https://reactjs.org/docs/hooks-intro.html)). -->