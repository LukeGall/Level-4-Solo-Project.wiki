# Matter JS notes

It is a 2D physics engine for shapes and objects, that could be useful to model the marbles going down the slope of the game board. Matter js has an internal engine that updates the animations for us.

Engine has a timescale object which will slow down animations, which could be useful. X, y starts from top left.

This is a very powerful library with some very interesting examples on their site, this could be a very powerful tool to use to make the environment but it may be difficult to apply the logic of the balls and components, may be easier to focus on the logic then add some animation?

Engine is the module for creating and maintains the physics engine while render is the module that visualizes the objects moving.

World module is used to provide methods and props to create and manipulate the world, i.e. gravity
Bodies is circles rectangles and other common solid bodies.

Body is used to manipulate properties of bodies ie density, velocity etc

Composites allow a quick creation of multiple bodies like a stack of rectangles 

It would definitely be possible to create Turing tumble using this library it might just be too powerful for what we need and be quite complicated to start with. 
