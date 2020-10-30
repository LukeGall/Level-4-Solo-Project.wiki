# JS Framework notes

The notes made will researching which JS framework would be most suitable for the project

## Angular vs React
Angular is made and maintained by Google using the Typescript as it's main language.

React is a front end JS lib for building UI interfaces, made by facebook. More interaction based way of working with the UI Elements.

React uses a virtual DOM so would be quicker to re-write elements of HTML Doc (Could include the board pieces).
Angular uses a real DOM so it needs to update the entire HTML tree even for little changes.

React is smaller and therefore faster to load up.

I already have a bit of knowledge of angular so it might be easier to start with.

Matter js could be used, plus also animejs and angular has it's own animation library.

## React notes
These notes were taken while undertaking the official react tutorial.

Mainly about composing complex UIs from lots of components which are smaller and more singular pieces of code. React will re update and render the components if the data changes.

Reach component class takes in prop and returns a react Element. Can put any JS expressions inside the JSX, so could be a different react class (say a component for the turing tumble).

Parent components can pass data down to child Elements using props, don't think it can go the other way. Components have state. State can be considered private.

Children props can pass state to each other using shared state stored in the parent component. Parent component can pass the state back down to the children by using props. Keeps the child components in sync.

In the tutorial we push state up from the lower down child component so it gets state from it's parent and uses the function provided by it. Making it a controlled component.

The tutorial recommends always keeping state immutable and replacing this with new objects instead of changing the existing state for error handling and the ability to check changes more easily in the future. Helps the react engine know when it should update it's rendering 


## Angular Notes

I know a little bit of angular already so it wouldn't be a complete deep dive into web dev and could probably help save some hours. It is fully component based, the components are the main building tools for the framework, each component consists of Typescript, html and css files.

Components are organised hierarchy, this will help force a good layout for my code and will help encourage good practices. Can support data flow from component to the template (property) and template to the component (event).

Can two way bind using these, using a fairly complex background of watchers. Got a slightly steeper learning curve by all accounts. Typescript is pretty similar to Java or C.