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
// Old way:
function App () {
  return <h1>This is the title of the page!</h1>
}

// Or ES6 way:
const App = () => {
  return <h1>This is the title of the page!</h1>
}
```

We can make this functional component dynamic and reusable by providing props. We do this by adding props in the brackets:    

```javascript
// Old way:
function App (props) {
  return <h1>This is the title of the page! Your name is: { props.name }</h1>
}

// Or extracting the properties in ES6 way:
const App = ({ name }) => {
  return <h1>This is the title of the page! Your name is: { name }</h1>
}
```

## What are life cycle methods?
**Life cycle methods** are a cycle of events that take place from the beginning of the component to the end of a component ([Source](https://programmingwithmosh.com/javascript/react-lifecycle-methods/#:~:text=What%20are%20React%20lifecycle%20methods,birth%2C%20growth%2C%20and%20death.)). First, life cycle methods could only be used using the class components. But since React version 16.8, we can also access life cycle methods through **hooks** when we write functional components([Source](https://stackoverflow.com/questions/44506207/reactjs-lifecycle-method-inside-a-function-component)). First I will explain how life cycle methods work within class components and then explain that hooks 'hook' into the life cycle methods within the functional components.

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

#### constructor() and state
There is also the **constructor()**. This method is called once when the component is started. In the constructor you use *'state'* which is an object in which values from the props are stored. States can be used to make the component reusable and updating without calling it every second. We create this state object by equating ```this.state``` with an object in which values are stored ([Source](https://medium.com/how-to-react/react-life-cycle-methods-with-examples-2bdb7465332b), [Source](https://reactjs.org/docs/state-and-lifecycle.html)):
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
As I mentioned, since version 16.8 we can use **hooks** within functional components. According to [React's documentation](https://reactjs.org/docs/hooks-overview.html), hooks are:
> *Functions within functional components that allow you to 'hook into' React's status and life-cycle methods.*.

So, we can use life cycle methods within functional components through *hooks*. For this reason, hooks can only be used within functional components.    

Like the original life cycle methods, there are a number of fixed hooks available in React, but you can also write your own. Examples of built-in hooks are: **useState()** and **useEffect()**. I will briefly explain what *useEffect()* and *useState()* are.

#### States within useState()
For class components we create a state by using the keyword ``` this``` inside the *constructor*. With hooks, on the other hand, we don't have to use *this*, just create a state directly in the component and store it as some sort of array:
```javascript
import React, { useState } from 'react';

function Person () {
  const [age, setAge] = useState(0);
}
```

What is actually happening here is the following:    
First, the useState hook must be **imported** to use states. Then we create a state using **useState()** and set the starting value equal to the number **0**. Finally we store it in a variable, in our case that is **age** (but this might as well have been called count or num) and we get a function that can update the variable age. In our case, this function is called **setAge**.     
This is similar to the this.setState() in the class clause, except that useState hook does not concatenate the old value and the new value ([Source](https://reactjs.org/docs/hooks-intro.html)). 
The advantage of this variable is that it can also be used outside of the component, while normally variables disappear from a function. ([Source](https://reactjs.org/docs/hooks-state.html)).    

And of course multiple states can also be created:
```javascript
import React, { useState } from 'react';

function Person () {
  const [age, setAge] = useState(0);
  const [height, setHeight] = useState(0);
  const [color, setColor] = useState("Blue");
}
```

#### useEffect()







<!-- #### Lifecycle methods in class components
The first lifecycle method we already encounter in the example from above is the **render()**. This method ensures that everything returned by the component can be rendered. In the example above, you can see that the render() method is used to call and render, among other things, the class component App. Furthermore, the class components has other lifecycle methods such as **componentDidMount()**, **componentDidUpdate()** and **componentWillUnmount()**. We use these other lifecycle methods to, for example, update the component when a prop changes ([Source](https://programmingwithmosh.com/javascript/react-lifecycle-methods/#:~:text=What%20are%20React%20lifecycle%20methods,birth%2C%20growth%2C%20and%20death.), [Source](https://reactjs.org/docs/state-and-lifecycle.html)). This makes the class component reusable and self-contained. -->