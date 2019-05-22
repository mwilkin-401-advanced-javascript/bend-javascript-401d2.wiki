Functional Programming or (FP) is a style of writing programs were everything is essentially wrapped in functions. These functions are small and reusable and can be called whenever they are needed. This process of using small, reusable functions, importantly, keeps the code more abstract helps keep the complexity of the program as low as possible. More specifically it is the process of building programs by utilizing pure functions, avoiding mutable data, shared state and side-effects.

Pure functions: is a function which 1. given the same inputs, always returns the same output, and 2. has no side-effects.

Side-effect: is any application state change that is observable outside the called function other than its return value. These include modifying any external variable or object property, logging to the console, writing to the screen, writing to a file, writing to the network, trigging an external process, calling any other function with side-effects. 

Share State: is any variable, object, or memory space that exists in a shared scope, or as the property of an object being passed between scopes.

Mutable: a mutable object is any object which can be modified after it’s created versus an immutable object is an object that can’t be modified after it’s created. 

Functional programming favors pure functions instead of shared state and side effects, immutability over mutable data, functional composition, lots of generic, reusable utilities that use higher order functions to act on many data types, declarative code. 
This is just a very brief look at FP, a topic I hope to delve into with more focus and detail in the near future. 
