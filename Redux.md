## Why we need to use Redux?
   - To manage the state of components.

## How does Redux work?
   - The component can only interact with the by triggering Redux Actions.
       ![work flow](https://github.com/thaqueubc/React_basics/blob/master/images/r4.JPG)
        <br /> 
       ![work flow](https://github.com/thaqueubc/React_basics/blob/master/images/r6.JPG)
## Adding Redux to the React app:
   - In the terminal type **npm install redux react-redux**.
   - Create a JS file called "store.js" into the project directory to store to keep the logic required to set up the redux store.
       ![redux store](https://github.com/thaqueubc/React_basics/blob/master/images/r7.JPG)
   - Update the index.js as follows: (wrap the App component inside of a provider) <br />
        ![redux provider](https://github.com/thaqueubc/React_basics/blob/master/images/r8.JPG)
   - Creating Redux Action:
     - Create an action creator function. In this example, createTodo is the action creator function and CREATE_TODO is the action type.
       <br />
         ![action creator](https://github.com/thaqueubc/React_basics/blob/master/images/r10.JPG)
   - Create Reducer:
     - A Reducer takes two arguments: state and action
     - When any action is triggered from anywhere of the code the reducer is called and the two arguments are passed to the reducer.
     - Use switch case and set the default case to **return state** so that if no change happens it can return the current state. Otherwise Redux will throw an error.

 