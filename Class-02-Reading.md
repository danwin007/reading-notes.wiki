# - Classes, Inheritance, Functional Programming

Everything in JavaScript can be considered an object. JavaScript does not enforce data types. That type can be changed on the fly as needed.

Because JavaScript doesn't enforce type, sometimes you can get errors that are hard to solve due to mistyping.

Devs in other languages use **object-oriented programming**. This lets them categorize data into distinct object types with data-specific rules.

JavaScript previously had no way to enforce that. But now JavaScript supports **classes** and lets us use object-oriented programming. 

A class defines object types. Some classes even have associated functions. Classes can be defined in relation to each other. This lets you create rules for your data. 

### [Article 1 - What is Functional Programming?](https://www.kidscodecs.com/big-o-wizards-war/) 

Functional programming is the process of building software by composing pure functions, avoiding shared state, mutable data, and side-effects. FP is declarative rather than imperative, and application state flows through functions. This is different from object-oriented programming where application state is usually shared and colocated with methods in objects.

Functional code is more concise, predictable, and easier to test. 

A pure function is a function which:
- given the same inputs, always returns the same output and 
- has no side-effects

Immutability: an immutable object is an object that can't be modified after it's created. This is not the same as const. 

Side Effect: any application state change that is observable outside the called function other than its return value. This includes:
- modifying any external variable or object property
- logging to the console
- writing to the screen
- writing to a file
- writing to the network
- triggering any external process
- calling any other functions with side-effects

Higher order function: any function that takes a function as an argument, returns a function, or both. Often used to:
- abstract or isolate actions, effects, or async flow control using callback functions, promises, monads, etc
- create utilities which can act on a wide variety of data types
- partially apply a function to its arguments or create a curried function for the purpose of reuse or function composition
- take a list of functions and return some composition of those input functions

Functional programming favors:
- pure functions over shared state & side effects
- immutability over mutable data
- function composition over imperative flow control
- lots of generic, reusable utilities that use higher order functions to act on many data types over methods that only operate on their colocated data
- declarative rather than imperative code
- expressions over statements
- containers & higher order functions over ad-hoc polymorphism

### [Article 2 - Inheritance and the prototype chain](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Inheritance_and_the_prototype_chain)
 
Inheritance: any function can be added to an object in the form of a property. The inherited function acts as any other property, including property shadowing. When inherited functions are executed, the value of `this` points to the inheriting object rather than the prototype object. 


## Discussion Questions:

1. What is one benefit of JavaScript not enforcing type?
- It allows you to change types on the fly as needed, creating flexibility in your code.
2. What is one downside of JavaScript not enforcing type?
- That flexibility can create weird errors when your variable becomes the wrong type.
3. Should the parameters of a function be changed when the function returns? Why or why not?
- It depends on the method of programming? I think in functional programming, you do not want the parameters to change when the function returns. But in object-oriented programming, that might be okay?
4. Describe a type of data that has rules, aside from the given examples of Number, Integer and Float. What are the rules the data should follow?
- I am not sure about this one. Are we talking about objects? Which have prototypes built into them? And which can inherit prototypes from higher level objects? 





