The spec has been moved to http://dep-lang.github.io/spec for now

# Halting

In Dep you can declare a special function property “Halt” to show that this function will always halt.

Obviously we cannot solve the halting problem, so there are many situations in which this is not possible, but when it can be statically proved that the fn halts, you may denote it so.