1. Manages underlying data.
2. Application state can be easily accessed.
3. Changing application state occurs only via actions.
4. Redux state is provided to React components via React-Redux, a small connector library.

If you need more info on **Redux**, you can look at: <https://www.pluralsight.com/courses/flux-redux-mastering>.  

### Create default application state

Add `src/server/defaultState.js` file:

- This is like a _fake_ database.
- This defines the initial state of the application.
- Here we have **users**, **groups**, **tasks** and **comments**, and each have their own properties.

```javascript
export const defaultState = {
    users:[{
        id:"U1",
        name:"Dev"
    },{
        id:"U2",
        name:"C. Eyo"
    }],
    groups:[{
        name:"To Do",
        id:"G1",
        owner:"U1"
    },{
        name:"Doing",
        id:"G2",
        owner:"U1"
    },{
        name:"Done",
        id:"G3",
        owner:"U1"
    }
    ],
    tasks:[{
        name:"Refactor tests",
        id:"T1",
        group:"G1",
        owner:"U1",
        isComplete:false,
    },{
        name:"Meet with CTO",
        id:"T2",
        group:"G1",
        owner:"U1",
        isComplete:true,
    },{
        name:"Compile ES6",
        id:"T3",
        group:"G2",
        owner:"U2",
        isComplete:false,
    },{
        name:"Update component snapshots",
        id:"T4",
        group:"G2",
        owner:"U1",
        isComplete:true,
    },{
        name:"Production optimizations",
        id:"T5",
        group:"G3",
        owner:"U1",
        isComplete:false,
    }],
    comments:[{
        id:"C1",
        owner:"U1",
        task:"T1",
        content:"Great work!"
    }]
};
```

### Create basic Redux store

The Redux store is going to provide the state to the application as necessary.  

#### Instal Redux

```console
# redux is at redux@4.0.0 in the original demo
npm install --save redux
```

#### Create new file to hold Redux store

Create the `Redux` store at `./src/app/store/index.jsx`:  

- **reducer** is a special function that always return a new state.
- This _Redux store_ is very basic and only works with `defaultState`.

```js
import { createStore } from 'redux';
import { defaultState } from '../../server/defaultState';

export const store = createStore(
    function reducer (state = defaultState, action) {
        return state;
    }
);
```

Import the store in `./app/index.jsx`:

- _console.log_ should load the application full state.

```javascript
import { store } from './store'

console.log(store.getState());
```

> **NOTE:** remove `console.log (store.getState())` after testing but keep the import statement!

- Run the application. You should see an `Object` element in the `console` which contains all the data we specified in `./src/server/defaultState.js`.

### Add Dashboard Component

Install the following dependencies:  

```console
# react@16.4.2 (version in demo) | react-dom turns jsx into html | react-redux@5.0.7 (version in demo)
npm install --save react react-dom react-redux
```

Add the `Dashboard` component at `src/app/components/Dashboard.jsx`:

- `.jsx` indicates that it is a React file.
- You always need to import React first: `import React from 'react';`.
- Here we use an arrow function to render the `Dashboard` component.

```jsx
import React from 'react';

export const Dashboard = ({groups}) => (
    <div>
        <h2>Dashboard</h2>
    </div>
);
```

We need to specify that we want to render the `Dashboard` component in the `app/index.jsx` file:  

> **NOTE:** the file was previously named `index.js` but you will need to rename it `index.jsx` and restart you dev server (if it was running).

```jsx
import { store } from './store'

import React from 'react';
import ReactDOM from 'react-dom';
import { Dashboard } from './components/Dashboard';

ReactDOM.render(
    <Dashboard/>,
    document.getElementById("app")
);
```

#### Connect the Dashboard to the Redux store

Use **React Redux** to connect the `Dashboard` component to the _Redux store_. The easiest way is to create a **parent component** which we are going to call `Main.jsx` (located at `src/app/components/Main.jsx`):  

- The **Provider** is an element which takes a store as a property and any connected component inside this **Provider** will have access to the store.

```jsx
import React from 'react';
import { Provider } from 'react-redux';
import { store } from '../store';

export const Main = () => (
    <Provider store={store}>
        <div>
            Dashboard goes here.
        </div>
    </Provider>
);
```

Update `index.jsx` to load `Main.jsx` component (which is our **main** component now):  

```jsx
import { store } from './store'

import React from 'react';
import ReactDOM from 'react-dom';
import { Main } from './components/Main';

ReactDOM.render(
    <Main/>,
    document.getElementById("app")
);
```

#### Connect Redux store data to Dashboard

Add `function mapStateToProps(state)` to `Dashboard` component and call `connect` from Redux.  

> **NOTE:** the [map function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) is a basic JavaScript function that simply maps every group in the json file.

```jsx
import React from 'react';
import { connect } from 'react-redux';

export const Dashboard = ({groups}) => (
    <div>
        <h2>Dashboard</h2>
        {
          groups.map(
            group => (
              <div>
                {group.name}
              </div>
            )
          )
        }
    </div>
);

function mapStateToProps(state) {
  return {
    groups:state.groups
  }
}

export const ConnectedDashboard = connect(mapStateToProps)(Dashboard);
```

Update `Main.jsx` and import the `ConnectedDashboard`:

```jsx
import React from 'react';
import { Provider } from 'react-redux';
import { store } from '../store';
import { ConnectedDashboard } from "./Dashboard";

export const Main = ()=>(
    <Provider store={store}>
        <div>
            {/*Dashboard goes here.*/}
            <ConnectedDashboard/>
        </div>
    </Provider>
);
```

### Create TaskList component

The `TaskList` component shows the tasks in each group. Add the `TaskList` component at `src/app/components/TaskList.jsx`:  

- The second argument of _mapStateToProps_ are the component properties: `const mapStateToProps = (state, ownProps) => {`. They are called **ownProps**.

```jsx
import React from 'react';
import { connect } from 'react-redux';

export const TaskList = ({tasks, name}) => (
    <div>
        <h3>
            {name}
        </h3>
        <div>
            {tasks.map(task=>(
                <div key={task.id}>{task.name}</div>
            ))}
        </div>
    </div>
);

const mapStateToProps = (state, ownProps) => {
    let groupID = ownProps.id;
    return {
        name: ownProps.name,
        id: groupID,
        tasks: state.tasks.filter(task=>task.group === groupID)
    };
};

export const ConnectedTaskList = connect(mapStateToProps)(TaskList);
```

- Update the `Dashboard` component to include the `TaskList` component:

```jsx
import React from 'react';
import { connect } from 'react-redux';
import { ConnectedTaskList } from './TaskList';

export const Dashboard = ({groups})=>(
    <div>
        <h2>Dashboard</h2>
        {groups.map(group=>(
            <ConnectedTaskList key={group.id} id={group.id} name={group.name}/>
        ))}
    </div>
);

function mapStateToProps(state) {
    return {
        groups:state.groups
    }
}

export const ConnectedDashboard = connect(mapStateToProps)(Dashboard);
```