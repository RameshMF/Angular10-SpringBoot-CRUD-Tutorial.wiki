In this chapter, we are going to learn the basics of styling and CSS in React with an example.

When it comes to react there are a couple of options to style react components:
1. Regular CSS stylesheets
2. Inline Styling
3. CSS Modules 

# 1. Regular CSS Stylesheets
Let's start with the first approach using regular CSS stylesheets. Here are the steps to use CSS stylesheets in react components.
### 1. Create a new file called "index.css" and insert some CSS code in it:
```css
.primary {
  background-color: black;
  color: white;
  font-family: Arial;
  text-align: center;
}

.font-xl {
  font-size: 72px;
}
```
### 2. Import the CSS Stylesheet in React component:
```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import './App.css';

class MyComponent extends React.Component {
  render() {
	return (
	  <div>
		 <h1>Hello CSS Style!</h1>
		 <p> Add a little style!.</p>
	  </div>
	);
  }
}

ReactDOM.render(<MyComponent />, document.getElementById('root'));
```
We can also conditionally apply a class based on props or state of the component. 

For example:
```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import './App.css';

class MyComponent extends React.Component {
  let className = props.primary ? 'primary' : ''

  render() {
	return (
	  <div>
		 <h1 className = {className } >Hello CSS Style!</h1>
	  </div>
	);
  }
}

ReactDOM.render(<MyComponent primary={true} />, document.getElementById('root'));
```

# 2. Inline Styling
To style an element with the inline style attribute, the value must be a JavaScript object.

You can also create an object with styling information, and refer to it in the style attribute:
Let's create a file named inline.js and add the following code to it:
```javascript
import React from 'react'
const heading = {
  fontSize: '72px',
  color: 'orange'
}

function Inline() {
  return (
    <div>
      <h1 style={heading}>Inline Styling</h1>
    </div>
  )
}

export default Inline
```
Note that the style attribute accepts a JavaScript object with camelCased properties rather than a CSS string.
For example: font-size should be camelCased to fontSize.

We can also directly insert a JavaScript object with the styling information:
```javascript
import React from 'react'
const heading = {
  fontSize: '72px',
  color: 'orange'
}

function Inline() {
  return (
    <div>
      <h1 style={{ fontSize: '72px', color: 'orange' }}>Inline Styling</h1>
    </div>
  )
}

export default Inline
```
Note: In JSX, JavaScript expressions are written inside curly braces, and since JavaScript objects also use curly braces, the styling in the example above is written inside two sets of curly braces {{}}.

# 