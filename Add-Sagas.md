We want to allow the user to create new tasks. This means that we want to allow the user to change the state of the application. This is possible with **Sagas**.  

1. `reducer` function must be updated to allow tasks array to be changed. If you are following the tutorial from the beginning, you will notice that we are just passing the `defaultState` of the application to the `reducer` function: `function reducer (state = defaultState, action) {return state;}`.
2. Tasks need random ID, reducers can't be random, therefore **Saga** or **Thunk** is needed.
3. Updated state is reflected automatically in React components because all of our components are **connected**.

### Sagas in Brief

You can use **Sagas** or **Thunks** to allow data transformation. You can use whichever you prefer.

1. Sagas run in the background of Redux applications.
2. Respond to actions by generating _"side-effects"_ (anything outside the app).
3. Sagas are denoted by a function star syntax (`function*`) which is not found in many other situations. This makes **Sagas** one of the only few places where **generators functions** are found.

### Generators in Brief

All **Sagas** are generators. A **generator** is a kind of JavaScript function. Standard functions return one value right away. However, generators can return any number of values: 3, 4, 5, 10, any number. Generators can return values later, not just right away. This is the **main difference** between a **generator functions** and a **basic functions**.  

> From [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function*), the `function*` declaration (`function` keyword followed by an asterisk) defines a _generator function_, which returns a [Generator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Generator) object.

1. Standard JavaScript functions (non-generator) return a single value, instantly.
2. Generators can return any number of values, not just one.
3. Generator values can be returned at a later time (asynchronously).

#### Example of Generator function

```javascript
function* myGenerator() {
    let meaning = 42;

    while (true) {
        meaning += 1;
        yield meaning;
    }
}
```

- `function*` indicates special generator function type.
- generator contains normal javascript code.
- `while (true)` loops can exist in generator functions. A `while(true)` loop, would normally cause a crash but it is acceptable inside a generator function as long as it has the **yield** keyword.
- `yield` keyword returns value to the generator's caller (can return many values). In this case, the value returned is `meaning`. It then waits until the generator is invoked again.
- Yields 43, 44, 45, ...

In this app, **Redux Saga** will be invoking these generators for us. For more info, take a look at <https://www.pluralsight.com/courses/redux-saga>, or the [official documentation](https://redux-saga.js.org/).  

### Add a button to create a _new task_

Update `TaskList.jsx`:

- add a button to create a _new task_: `<button onClick={() => createNewTask(id)}>Add New</button>`.
- add `mapDispatchToProps` to pass the new method `createNewTask` to the component. We don't pass it through the existing `mapStateToProps` method.
- add `mapDispatchToProps` to `connect` method which should provide access to `createNewTask` to the component.
- add `createNewTask` as component property: `export const TaskList = ({tasks, name, id, createNewTask}) => (`.

```jsx
import React from 'react';
import { connect } from 'react-redux';

export const TaskList = ({tasks, name, id, createNewTask}) => (
    <div>
        <h3>
            {name}
        </h3>
        <div>
            {tasks.map(task=>(
                <div key={task.id}>{task.name}</div>
            ))}
        </div>
        <button onClick={() => createNewTask(id)}>Add New</button>
    </div>
);

const mapStateToProps = (state, ownProps)=>{
    let groupID = ownProps.id;
    return {
        name: ownProps.name,
        id: groupID,
        tasks: state.tasks.filter(task=>task.group === groupID)
    };
};

const mapDispatchToProps = (dispatch, ownProps)=>{
    return {
        createNewTask(id) {
            console.log("Creating new task...", id);
        }
    };
};

export const ConnectedTaskList = connect(mapStateToProps, mapDispatchToProps)(TaskList);
```

You should be able to see the `Add New` button and if you enter the console, each time you click the button, it logs _"Creating new task..."_!

### Add `requestTaskCreation` and `createTask` mutations

Create a new file at `app/store/mutations.js`. This file is a template for all the changes to the application state:

- `REQUEST_TASK_CREATION` and `CREATE_TASK` are mutations.
- `requestTaskCreation` and `createTask` are methods that automatically create objects to **do** these mutations.
- `createTask` will be dispatched by the **saga** once it's finished creating this object complete with its own random ID.

```jsx
export const REQUEST_TASK_CREATION = `REQUEST_TASK_CREATION`;
export const CREATE_TASK = `CREATE_TASK`;

export const requestTaskCreation = (groupID) => ({
    type:REQUEST_TASK_CREATION,
    groupID
});

export const createTask = (taskID, groupID, ownerID) => ({
    type:CREATE_TASK,
    taskID,
    groupID,
    ownerID
});
```

Update `TaskList` component:

- import `requestTaskCreation` from `mutation.js`.
- add a call to `dispatch` function in `createNewTask` method which will _dispatch_ the `requestTaskCreation` mutation with the id provided.

```jsx
import React from 'react';
import { connect } from 'react-redux';
import { requestTaskCreation } from '../store/mutations';

export const TaskList = ({tasks, name, id, createNewTask})=>(
    <div className="card p-2 m-2">
        <h3>
            {name}
        </h3>
        <div>
            {tasks.map(task=>(
                <div key={task.id}>{task.name}</div>
            ))}
        </div>
        <button onClick={ () => createNewTask(id) }>Add New</button>
    </div>
);

const mapStateToProps = (state, ownProps)=>{
    let groupID = ownProps.id;
    return {
        name: ownProps.name,
        id: groupID,
        tasks: state.tasks.filter(task=>task.group === groupID)
    };
};

const mapDispatchToProps = (dispatch, ownProps)=>{
    return {
        createNewTask(id) {
            console.log("Creating new task...", id);
            dispatch(requestTaskCreation(id));
        }
    };
};

export const ConnectedTaskList = connect(mapStateToProps, mapDispatchToProps)(TaskList);
```

### Add logging to store actions

To help us understand what is going on, we want to add _logging_ **(console logging, not user login!)**.

#### Add logger

```console
# redux-logger@3.0.6 (at the original time of the demo)
$ npm install --save redux-logger
```

#### Add logger to `index.js`

Update the `store/index.js` file:

- import `createLogger` from `redux-logger`.
- add a second import from `redux` called `applyMiddleware`.
- add a second argument to `createStore` for `redux-logger` to work: `applyMiddleware(createLogger())`.

```js
import { createStore, applyMiddleware } from 'redux';
import { defaultState } from '../../server/defaultState';
import { createLogger } from 'redux-logger/src';

export const store = createStore(
    function reducer (state = defaultState, action) {
        return state;
    },
    applyMiddleware(createLogger())
);
```

Now, whenever we dispatch an action, we will see it in the console! _(Example: `action REQUEST_TASK_CREATION`)_

### Create a saga

Usually, actions change the state of the application. However, for actions that require some kind of randomness, like `TASK_CREATION`, we need an intermediary like a **saga**. A **saga** will deal with this unusual request.

#### Add redux-saga

```console
# redux-saga@0.16.2 (at the original time of the demo)
$ npm install --save redux-logger redux-saga
```

#### Add uuid library

We need a library to generate random strings.

```console
# uuid will generate random id
$ npm install --save uuid
```

#### Using Mock Files During Development

- Files with `.mock` extension indicate the file does not contain the true business logic.
- Used to reduce complexity (eg., does not depend on server).
- Mocks are commonly used in testing framework such as **Jest**.

#### Create a "mock" saga to interact with the "server" (the server doesn't exist yet)

Add a new **saga** at `store/sagas.mock.js`. All the **real sagas** will be communicating with the server, but until we have that, we are going to use these **mocks** that will do it on their own:

- You will need all the `import` statements.
- `taskCreationSaga` is a **saga** to create a _new task_.
- `take` function will stop until the specified action is dispatched. In this context, `groupID` is a property we get from the action. This is why we can log it just after.
- The `ownerID` is hardcoded to `'U1'` because no login has been implemented.
- The `taskID` needs to be a random string so we call our random generator `uuid()`.
- `put` function will send the action to the store. The mutation we want to send is the `createTask` mutation.

```js
import { take, put, select } from 'redux-saga/effects';
import * as mutations from './mutations';
import { v1 as uuid } from 'uuid';

export function* taskCreationSaga() {
    while (true) {
        const {groupID} = yield take(mutations.REQUEST_TASK_CREATION);
        console.log("Got group ID", groupID);
        const ownerID = 'U1';
        const taskID = uuid();
        yield put(mutations.createTask(taskID, groupID, ownerID));
    }
}
```

To run the **saga**, update `store/index.js`:

- add import `createSagaMiddleware` from `redux-saga` and assigned to `const sagaMiddleware`.
- import all sagas from `sagas.mock.js`.
- import all mutations from `mutations.js`.
- import `combineReduces` from `redux`. It creates a reducer that deals with each collection in our state differently.
- replace `reducer` function with `combineReducers` function.
- `combineReducers` takes objects as argument. The name of each property of the object corresponds to the collection.

```js
import { createStore, applyMiddleware, combineReducers } from 'redux';
import { defaultState } from '../../server/defaultState';
import { createLogger} from 'redux-logger/src';
import createSagaMiddleware from 'redux-saga';

const sagaMiddleware = createSagaMiddleware();
import * as sagas from './sagas.mock';
import * as mutations from './mutations';

export const store = createStore(
    combineReducers({
        tasks(tasks = defaultState.tasks, action) {
            switch (action.type) {
                case mutations.CREATE_TASK:
                    return [...tasks, {
                        id:action.taskID,
                        name:"New Task",
                        group: action.groupID,
                        owner: action.ownerID,
                        isComplete: false
                    }]
            }
            return tasks;
        },
        comments(comments = defaultState.comments) {
            return comments;
        },
        groups(groups = defaultState.groups) {
            return groups;
        },
        users(users = defaultState.users) {
            return users;
        }
    }),
    applyMiddleware(createLogger(), sagaMiddleware)
);

for (let saga in sagas) {
    sagaMiddleware.run(sagas[saga]);
}
```

### Add a Task Detail page

The **Task Detail** page will allow users to modify the tasks.

#### Implementing tasks details Route. Part 1: Displaying data

1. Add route which displays the details of a single task
2. Route will implement forms and buttons to allow user to change data
3. Router will be used to indicate which task should be viewed
4. Interactions which mutate the state will be added later

Create a new file `app/components/TaskDetail.jsx`:

- Import `React`, `connect` and `Link`.
- Add all the component UI.
- Add `mapStateToProps` function.

```jsx
import React from 'react';
import { connect } from 'react-redux';
import { Link } from 'react-router-dom';

const TaskDetail = ({
                        id,
                        comments,
                        task,
                        isComplete,
                        groups
                    }) => {
    return (
        <div>
            <div>
                <input type="text" value={task.name} className="form-control form-control-lg"/>
            </div>

            <form className="form-inline">
                <span>
                    Change Group
                </span>
                <select className="form-control">
                    {groups.map(group => (
                        <option key={group.id} value={group.id}>
                            {group.name}
                        </option>
                    ))}
                </select>
            </form>

            <form className="form-inline">
                <input type="text" name="commentContents" autoComplete="off" placeholder="Add a comment" className="form-control"/>
                <button type="submit" className="btn">Submit</button>
            </form>

            <div>
                <Link to="/dashboard">
                    <button>
                        Done
                    </button>
                </Link>
            </div>
        </div>
    )
}

function mapStateToProps(state,ownProps) {
    let id = ownProps.match.params.id;
    let task = state.tasks.find(task => task.id === id);
    let groups = state.groups;

    return {
        id,
        task,
        groups,
        isComplete: task.isComplete
    }
}

export const ConnectedTaskDetail = connect(mapStateToProps)(TaskDetail);
```

Update `components/Main.jsx`:

- Add a route to the new `TaskDetail` component.
- Import `TaskDetail` component.
- The `match` argument is the path id.

```jsx
import React from 'react';
import { Provider } from 'react-redux';
import { store } from '../store';
import { ConnectedDashboard } from './Dashboard';
import { BrowserRouter, Route, } from 'react-router-dom';
import { ConnectedNavigation } from './Navigation';
import { ConnectedTaskDetail} from './TaskDetail';

export const Main = ()=>(
    <BrowserRouter>
        <Provider store={store}>
            <div className="container mt-3">
                <ConnectedNavigation/>
                {/*<ConnectedDashboard/>*/}
                <Route
                    exact
                    path="/dashboard"
                    render={() => (<ConnectedDashboard/>)}
                />
                <Route
                    exact
                    path="/task/:id"
                    render={({ match }) => (<ConnectedTaskDetail match={match}/>)}
                />
            </div>
        </Provider>
    </BrowserRouter>
)
```

Update `components/TaskList.jsx`:

- Import `Link` from `react-router-dom`.
- For every task that is mapped, we render a **link** to its task page: `` Link to={`/task/${task.id}`} ``.

```jsx
import React from 'react';
import { connect } from 'react-redux';
import { requestTaskCreation} from '../store/mutations';
import { Link} from 'react-router-dom';

export const TaskList = ({tasks, name, id, createNewTask})=>(
    <div>
        <h3>
            {name}
        </h3>
        <div>
            {tasks.map(task => (
                <Link to={`/task/${task.id}`} key={task.id}>
                    <div>{task.name}</div>
                </Link>
            ))}
        </div>
        <button onClick={() => createNewTask(id)}>Add New</button>
    </div>
);

const mapStateToProps = (state, ownProps)=>{
    let groupID = ownProps.id;
    return {
        name: ownProps.name,
        id: groupID,
        tasks: state.tasks.filter(task=>task.group === groupID)
    };
};

const mapDispatchToProps = (dispatch, ownProps)=>{
    return {
        createNewTask(id) {
            console.log("Creating new task...", id);
            dispatch(requestTaskCreation(id));
        }
    };
};

export const ConnectedTaskList = connect(mapStateToProps, mapDispatchToProps)(TaskList);
```

#### Implementing tasks details Route. Part 2: Mutating data

1. Add methods which _dispatch_ actions when form elements of the task detail are interacted with
2. Add clauses to **Redux** reducer which causes state to be changed in response to relevant action

##### Add methods which _dispatch_ actions when form elements of the task detail are interacted with

Update `components/TaskDetail.jsx`:

- Modify the `button` output text (Reopen/Complete).
- Add `mapDispatchToProps` function.
- import all `mutations` from `mutations.js`.
- After adding the **mutations** to `mapDispatchToProps` function, pass the new functions as arguments to `TaskDetail` component.
- Pass `mapDispatchToProps` as a second argument to `connect` function.
- Add `setTaskGroup` and `setTaskName` to `mapDispatchToProps` and pass them as arguments to `TaskDetail` component.
- Add `onChange={setTaskName}` to `input` button.
- Add `onChange={setTaskGroup}` to `select` dropdown.

```jsx
import React from 'react';
import { connect } from 'react-redux';
import { Link } from 'react-router-dom';
import * as mutations from '../store/mutations';

const TaskDetail = ({
                        id,
                        comments,
                        task,
                        isComplete,
                        groups,

                        setTaskCompletion,
                        setTaskGroup,
                        setTaskName
                    })=>{
    return (
        <div>
            <div>
                <input type="text" value={task.name} onChange={setTaskName} className="form-control form-control-lg"/>
            </div>

            <button onClick={() => setTaskCompletion(id,!isComplete)}>
                {isComplete ? `Reopen` : `Complete`} This Task
            </button>

            <form className="form-inline">
                <span>
                    Change Group
                </span>
                <select onChange={setTaskGroup} value={task.group} className="form-control">
                    {groups.map(group=>(
                        <option key={group.id} value={group.id}>
                            {group.name}
                        </option>
                    ))}
                </select>
            </form>

            <form className="form-inline">
                <input type="text" name="commentContents" autoComplete="off" placeholder="Add a comment" className="form-control"/>
                <button type="submit" className="btn">Submit</button>
            </form>

            <div>
                <Link to="/dashboard">
                    <button className="btn btn-primary mt-2">
                        Done
                    </button>
                </Link>
            </div>
        </div>
    )
}

function mapStateToProps(state,ownProps) {
    let id = ownProps.match.params.id;
    let task = state.tasks.find(task=>task.id === id);
    let groups = state.groups;

    return {
        id,
        task,
        groups,
        isComplete: task.isComplete
    }
}

function mapDispatchToProps(dispatch, ownProps) {
    let id = ownProps.match.params.id;
    return {
        setTaskCompletion(id,isComplete){
            dispatch(mutations.setTaskCompletion(id,isComplete));
        },
        setTaskGroup(e){
            dispatch(mutations.setTaskGroup(id,e.target.value));
        },
        setTaskName(e){
            dispatch(mutations.setTaskName(id,e.target.value));
        }
    }
}

export const ConnectedTaskDetail = connect(mapStateToProps, mapDispatchToProps)(TaskDetail);
```

Update `store/mutations.js`:

- Add constants: `SET_TASK_COMPLETE`, `SET_TASK_GROUP`, `SET_TASK_NAME`.
- Add action creators: `setTaskCompletion`, `setTaskGroup`, `setTaskName`.

```js
export const REQUEST_TASK_CREATION = `REQUEST_TASK_CREATION`;
export const CREATE_TASK = `CREATE_TASK`;
export const SET_TASK_COMPLETE = `SET_TASK_COMPLETE`;
export const SET_TASK_GROUP = `SET_TASK_GROUP`;
export const SET_TASK_NAME = `SET_TASK_NAME`;

export const requestTaskCreation = (groupID) => ({
    type:REQUEST_TASK_CREATION,
    groupID
});

export const createTask = (taskID, groupID, ownerID) => ({
    type:CREATE_TASK,
    taskID,
    groupID,
    ownerID
});

export const setTaskCompletion = (id, isComplete) => ({
    type:SET_TASK_COMPLETE,
    taskID: id,
    isComplete
});

export const setTaskGroup = (id, groupID) => ({
    type:SET_TASK_GROUP,
    taskID: id,
    groupID
});

export const setTaskName = (id, name) => ({
    type:SET_TASK_NAME,
    taskID: id,
    name
});
```

##### Add clauses to **Redux** reducer which causes state to be changed in response to relevant action

Update `store/index.js` _(reducer)_:

- Add new case `mutations.SET_TASK_COMPLETE`.
- Add new cases for `mutations.SET_TASK_NAME` and `mutations.SET_TASK_GROUP`.

```js
import { createStore, applyMiddleware, combineReducers } from 'redux';
import { defaultState } from '../../server/defaultState';
import { createLogger} from 'redux-logger/src';
import createSagaMiddleware from 'redux-saga';

const sagaMiddleware = createSagaMiddleware();
import * as sagas from './sagas.mock';
import * as mutations from './mutations';

export const store = createStore(
    combineReducers({
        tasks(tasks = defaultState.tasks, action) {
            switch (action.type) {
                case mutations.CREATE_TASK:
                    return [...tasks, {
                        id:action.taskID,
                        name:"New Task",
                        group: action.groupID,
                        owner: action.ownerID,
                        isComplete: false
                    }]
                case mutations.SET_TASK_COMPLETE:
                    return tasks.map(task => {
                       return (task.id === action.taskID) ?
                           {...task, isComplete:action.isComplete} :
                           task;
                    })
                case mutations.SET_TASK_NAME:
                    return tasks.map(task => {
                        return (task.id === action.taskID) ?
                            {...task, name:action.name} :
                            task;
                    })
                case mutations.SET_TASK_GROUP:
                    return tasks.map(task => {
                        return (task.id === action.taskID) ?
                            {...task, group:action.groupID} :
                            task;
                    });
            }
            return tasks;
        },
        comments(comments = defaultState.comments) {
            return comments;
        },
        groups(groups = defaultState.groups) {
            return groups;
        },
        users(users = defaultState.users) {
            return users;
        }
    }),
    applyMiddleware(createLogger(), sagaMiddleware)
);

for (let saga in sagas) {
    sagaMiddleware.run(sagas[saga]);
}
```

### Front End Summary

1. Webpack is useful as it allows us to write code using imports and with JSX.
2. Redux is a reliable and convenient way to store and manage our application state.
3. React components often contain forms used by the end user.
4. Using React-Redux, React components can update automatically to reflect data.
