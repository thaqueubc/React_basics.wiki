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
     - Create an action creator function. In this example, createTodo is the action creator function.
         ![action creator](https://github.com/thaqueubc/React_basics/blob/master/images/r10.JPG)
 