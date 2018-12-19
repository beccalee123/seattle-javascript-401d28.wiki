# Functional Programming Vocabulary List:
**Functional Programming:** a style of writing programs by composing functions

**Specs:** Like laws. You can think of them as classes or constructor functions that implement some methods according to specification

**Functors:** Any class or constructor function, or a datatype that stores a value and implements the map method. An array is an example of a functor.

**Monads:** Monads are classes or constructor functions that store data and implements map, ap, of, and chain methods to do something with the stored data, per the spec. Since monads can implement the map method, they are technically also Functors. Generic monads are not typically used, but more specific ones are.

**Maybe Monads:** A class that implements Monad spec, but takes care of `null` or `undefined` values. If the stored data is null or undefined, its map function doesn't run, thus negating any issues with null or undefined. Used when dealing with null values. Great to use if you have default values to replace null errors.

**Either Monads:** Either Monad provides two constructors: `Either.Left` and `Either.Right`. Both are Monads. The idea is to store errors/exceptions in Left and useful values in Right. Great for dealing with multiple functions when they can all potentially throw an error. They can quit immediately after encountering an error so we can easily figure out where it occurred.  

**Currying:** converts a function that takes multiple parameters into a function that takes a single parameter at a time. It won't run until all parameters are passed

---
Definititions created from source reading: [Functional Programming In JavaScript — With Practical Examples by rajaraodv ](https://medium.freecodecamp.org/functional-programming-in-js-with-practical-examples-part-1-87c2b0dbc276)
