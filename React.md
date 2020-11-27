To start with React it is important to understand how it works and how to write the code in React.

## What is JSX?
In React you can use the syntax **JSX**. *JSX* stands for **J**ava**S**cript **X**ML and looks like a combination of JavaScript and HTML ([Source](https://stackoverflow.com/questions/39461805/what-does-jsx-stand-for), [Source](https://reactjs.org/docs/introducing-jsx.html)):    

```JSX
const paragraph = <p>Hello, this is JSX.</p>;
```    

Now that we know what it is, the question of course is why you would use this. It is not a requirement to use within React, but it does ensure that you no longer have to worry about loose JavaScript and HTML files. It can also be used with *components*.

## What are components?
React is a framework based on **components**. According to [freecodecamp](https://www.freecodecamp.org/news/react-components-jsx-props-for-beginners/) *components* are independent, reusable pieces of code that can divide the User Interface into smaller parts. Examples of components are: navigations, articles, titles, buttons, etc.

You can write components in two ways: by using **functional components** or **class components**. Both ways allow you to use JSX and inputs called 'props'. But the difference between functional and class components is in the *states* and *lifecycle methods* ([Source](https://reactjs.org/docs/components-and-props.html)). 

#### Class components
If you use a "state" in a *class component*, you actually ensure that this component can update itself when needed. As the example of React's documentation describes it: A Clock component that updates itself when a second has passed while you only have to render the Clock component once. Class components must always have a *constructor()* function in which the state of a variable is stored in the keyword *"this"*. It also uses *render()* to render the component. Here the JSX syntax is used to, for example, render a new title. You can also use the lifecycle methods *componentDidMount()*, *componentWillUnmount()* and  *this.setState()* to update the state when something changes ([Source](https://reactjs.org/docs/components-and-props.html), [Source](https://reactjs.org/docs/state-and-lifecycle.html)).

#### Function components
In *function components*, the state is slightly different. The idea still remains that you let the component update itself when necessary, but **hooks** are used here. 