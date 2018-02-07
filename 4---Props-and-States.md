# States and Props
Components are added to containers and configured with properties (props).  The props are then available to the component to use as variables through the props variable.  Components access props via `this.props` when using classes and `props` directly (passed into the function) when using Stateless Functional Components.

In this example lets build a `Rooms` component that will render an array of `Room` objects.

The code look very familiar as it extends from the `React.Component` abstract class and implements the `render` function.

```
import React from 'react';

import Room from '../room/Room';
import rooms from '../../data/rooms';
import './Rooms.css';

class Rooms extends React.Component {

    render() {
        return (
            <div className='rooms'>
                {
                    rooms.map( (room, index) =>
                        <Room key={index} name={room.name} av={room.av} seats={room.seats}/>
                    )
                }
            </div>
        )
    }
}

export default Rooms;
```

There's a new concept here which is the `map` function that will allow you to iterate over the `rooms` object and return a JSX element. The `Room` component exposes 3 properties.  The `name`, `av`, and `seats` properties.  Each one of these properties can then be utilized from within the component.

The `Room` component looks like this

```
import React from 'react';
import PropTypes from 'prop-types';

import './Room.css';

class Rooms extends React.Component {

    state = {
        selected: false
    };

    render() {
        let cn = 'room ';
        cn += this.props.av ? 'av ' : '';
        cn += this.state.selected ? 'selected ' : '';

        return (
            <div className={cn} onClick={() => this.setState({selected: !this.state.selected})}>
                <span className="name">{this.props.name}</span>
                <span className="seats">Seats {this.props.seats}</span>
            </div>
        )
    }
}

Rooms.propTypes = {
    name: PropTypes.string.isRequired,
    av: PropTypes.bool,
    seats: PropTypes.number
};

export default Rooms;
```

The `Room` component uses a new concept being the `state` object.  The `state` object can be thought of as an internal data model for the component maintaining the state of the component.  In the example above, the `Room` component listens for `onClick` events of the `div` element and then changes the state of the component by calling the `setState` function.  The `setState` function takes a object which identifies the properties of the state to call.  

```
this.setState({
  prop: value
});
```

When the setState function is invoked this informs react that, hey something has changed, go through the lifecycle  functions and evaluate if the `render` function needs to get called again to reflect the new state.