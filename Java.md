# In/Out

## Input
```java
import java.util.Scanner;
Scanner myObj = new Scanner(System.in);
String userName = myObj.nextLine();
```

## Output
```java
import java.util.Scanner;
system.out.println("a = " + a);
```


# Inheritance
In Java, inheritance is achieved by using the `extends` keyword in the child class declaration, and the name of the chosen parent class. Java only allows **one parent**.

The child class then has all the data and methods of the parent class (however may not be able to access them if they're marked private, but they're still there).

In Java the parent class is called the superclass, and the child is called the subclass.

The superclass data and method can be accessed by referencing the `super` keyword.

## Extend Keyword
The inheritance extends relationship is meant to model an "is-a" relationship: a triangle is a polygon.

So, we would expect Triangle to extend Polygon

This super- and sub-class relationship extends to a hierarchy - if A extends B and B extends C:
* A is a subclass of both B and C (and has all the properties of both).
* B is a subclass of C, but a superclass of A (so it can do all the things C can, but not the extra stuff A can).
* C is a superclass of B and A (it can't do the new things A and B add).

## Access
Each class in the hierarchy then has access to non-private methods and data from all its superclasses.

The immediate superclass can be accessed with the super keyword

Constructors from the immediate superclass can be called by super(...) in a similar fashion to using this(...) to call other constructors in the same class.

For multiple level hierarchy with same methods and/or data members:
* The lowest level method will be run.
* The highest level variable will be used.

## Abstract Classes
Java also allows us to declare classes to be partially complete, and require that they be completed by their subclasses.

This is achieved through the use of the abstract keyword.

An abstract class can still have constructors, but it cannot be instantiated by itself, only its subclasses (that aren't abstract) can.

```java
import java.util.ArrayList;
import java.util.Arrays;

//Polygon is declared abstract, it can't be instantiated
//(i.e. no objects of base type Polygon can be created),
//because it's not complete.
public abstract class Polygon {

    ArrayList<Point> points;
    String shapeName;
    
    public Polygon() {
        this.points = new ArrayList<Point>();
    }
        
    public Polygon(Point... points) {
        this();
        this.points.addAll(Arrays.asList(points));
        this.shapeName = "Polygon";
    }
    
    //The area method now has to be completed by any non-abstract
    //subclasses.
    public abstract double area();
    
    @Override
    public boolean equals(Object obj) {
        if (null == obj) return false;
        if (!this.getClass().equals(obj.getClass())) return false;
        for (Point p : this.points) if (!other.points.contains(p)) return false;
        for (Point p : other.points) if (!this.points.contains(p)) return false;
        return true;
    }
    
    @Override
    public String toString() {
        String output = shapeName + ": {";
        for (int i = 0; i < points.size() - 1; ++i) output += points.get(i) + ", ";
        if (points.size() > 0) output += points.get(points.size() - 1);
        output += "}";
        return output;
    }
}
```

# Interface
An interface is akin to an abstract class with no data members.

The `extend` equivalent of interface is `implement`.

Interfaces look a lot like classes, with four main differences:
* Interface keyword used to declare interface.
* No data member.
* No method code.
* No constructor.

```java
public interface Polygon {
    public double area();
}
```
```java
public interface A extends B {
    public void methodA();
}

public interface B {
    public int methodB();
}
```

# Polymorphism

# Abstract Class

# Encapsulation

# Generics

# Type Parameter