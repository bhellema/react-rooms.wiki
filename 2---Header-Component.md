To begin understanding how components work in react we're going to take the <header> element from the branch 1 - Initial and turn it into a live component.

In react components are made up of 2 primary concepts. props and state.  The props of a component are passed in from the container that it exists in.  The state object represents the internal state of the component.  As applications grow and application hierarchy gets more complicated, frameworks like react-redux can help separate the data from the component.

1. Open App.js, and observe lines 9 - 12 the header component.  
2. Delete the `p` element with the `className=App-intro`.

NOTE: 
   In React classes are added to components and elements by using the attribute className.

Actions:

1. In the source directory create a new directory called `components`.
2. In the `component` directory create a folder called `header`.
3. In the `header` directory create a file called `Header.jsx`.

## Component Design
To build a component there are two ways to construct a component.

1. Stateless Functional Component - no state or lifecycle methods
2. React.Component - lifecycle methods

## Stateless Components 
To build a Header component let's start with the stateless functional component.

In the Header.jsx file add the following:

```
import React from 'react';
import PropTypes from 'prop-types';

const Header = (props) => {
   return (
      <header>			
         <h1>{props.title}</h1>
         <img src={props.logo} className="App-logo" alt="logo" />
      </header>
   )	
}

Header.propTypes = {
   title: PropTypes.string.isRequired
}

export default Header;
```

The Header is a function that returns JSX that uses the curly braces to bind the UI to the variable's values.

QUESTION: what is this [PropTypes](https://reactjs.org/docs/typechecking-with-proptypes.html) import?

## React.Component
Second way of creating a react component is by extending the `React.Component` abstract class. 

```
import React from 'react';

class HeaderBar extends React.Component {
	
}
```

The above doesn't really do much until we implement a `render()` function that provides the HTML markup to generate the component.

```
import React from 'react';
import './HeaderBar.css';

class HeaderBar extends React.Component {

    render() {
        return (
            <header className="headerBar">          
                <h1>{this.props.title}</h1>
                <img src={this.props.logo} className="App-logo" alt="logo" />
            </header>
        )
    }
}

export default HeaderBar;
```

Here we three new concepts.  
1. The render function returns the markup for the component.
2. A import of a css file.
3. The use of `this` to reference the `props` of the component.

Because the component is a ES6 class we must use `this` to reference variables of the class, where the Stateless Functional Component doesn't have a `this` but is a pure function.

Next section is about [[styles|3---Styling]]