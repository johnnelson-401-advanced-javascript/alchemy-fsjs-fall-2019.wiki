# What is Event Driven Programming?
It is the concept of allowing callback functions to respond when events are triggered.  
  
- An Event Handler is a callback function that will be called when an event is triggered.  
- A Main Loop listens for event triggers and calls the associated event handler for that event. 

### It is Object Oriented Programming + Event-Driven Programming
We create objects that are callback functions that contain everything needed about how they will operate. Those objects are called up when events are triggered.

This creates a state where our project can be listening for events and dynamically changing as the user interacts. It also can quickly cause minor errors to become major ones.

- Memory leaks are the accumulation of excess garbage objects and can be avoided by turning off listeners when they are deprecated.   

- To avoid headaches we separate as many functions as we can so they are just objects that our event handler can call upon as needed.