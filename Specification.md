Temporary (Pre)Dep Language Specification

This will definitely move, at the very least to a markdown file in the source code.

Right now this is just going to be mostly example code to get this out here

# Purpose

Dep has one clear goal: if it compiles, it has been proven correct! The author adds "properties" to methods and classes that specify preconditions, postconditions, and representation invariants. With this information Dep can prove at compile time that all of your code meets these specifications.

# Properties

How do these work? Take this function that returns the sum of its arguments

```
fn sum(i32 left, i32 right) -> i32 {
  return left + right;
}
```

We can define what properties about the result will always be true, by defining the postcondition of `sum()`. The postcondition can always be defined using the `Post` property

```
prop Post for Sum(i32 a, i32 b) -> i32 res {
  res = a + b
}
```