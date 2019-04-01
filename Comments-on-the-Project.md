# In General
TODO: Write something here

## Design Patterns Are Not a Magic Wand
While the structure of our classes was well-defined with the Interpreter pattern, this did not magically make them easy to implement. It was still difficult to synchronize our three different ideas on how CPS was going to work internally, just like any other project.

## Scaled was a nightmare
The problem with cps::Scaled is twofold: 1) It needs to handle simple shapes and compound shapes differently, and 2) It needs to change the width and height of shapes, which is functionality that is carefully hidden from the public interface of CPS. 
Because of this, Scaled sat in an ambiguous spot in between a Shape and a CompoundShape. I eventually made the decision to make Scaled inherit from CompoundShape, which in retrospect was maybe not a good idea. I had to re-write a lot of perfectly good code to make that work, and also give access to the set_width and set_height functions by making Scaled a friend of Shape. The result is that I bent the rules of the design pattern, which I was not proud of and which took way too much time.
