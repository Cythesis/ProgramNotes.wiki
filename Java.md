# Inheritance
In Java, inheritance is achieved by using the `extends` keyword in the child class declaration, and the name of the chosen parent class. Java only allows **one parent**.

The child class then has all the data and methods of the parent class (however may not be able to access them if they're marked private, but they're still there).

In Java the parent class is called the superclass, and the child is called the subclass.

## Extend Keyword
The inheritance extends relationship is meant to model an "is-a" relationship: a triangle is a polygon.

So, we would expect Triangle to extend Polygon

This super- and sub-class relationship extends to a hierarchy - if A extends B and B extends C:
* A is a subclass of both B and C (and has all the properties of both).
* B is a subclass of C, but a superclass of A (so it can do all the things C can, but not the extra stuff A can).
* C is a superclass of B and A (it can't do the new things A and B add).


# Polymorphism

# Interface

# Abstract Class

# Encapsulation

# Generics

# Type Parameter