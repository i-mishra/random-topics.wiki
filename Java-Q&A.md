[Why Strings are designed as immutable/final?](#1)  
[Understand and comment on "interfaceType-A obj = new classType-B()".](#2)    
[Understand and comment on typecasting "A obj = (A)obj-from-interface-B".](#3)    
[Can superclass object be typecasted to its subclass (subclass may have additional methods)?](#4)    
[If returnType is an interface, we return the object that implements that interface. In such scenario, does the return object loose state & behaviors that's not present in the interface? Can we call methods on object which does not come from the interface?](#5)    
[If an interface is already in use, and you intend to add few methods, how would you do that?](#6)    
[Why are we suggested to code to interfaces?](#7)    
[Basic pillars of OOPs?](#8)    
[Anonymous classes?](#9)    
[Lambda expressions?](#10)    
[Enum?](#11)    
[](#12)    

<a name="1"/>

#### Why Strings are designed as immutable/final?
- String Pool: JVM maintains a pool of Strings, and one String in the pool can be referred by multiple objects. This way Java Runtime saves a lot of heap space because different String variables can refer to the same String variable in the pool. In this model, immutability would be mandatory, else change by one would be reflected to all the associated objects. Thus String class was declared final making it immutable.
- Synchronization: Since String is immutable, it is safe for multi-threading. A single String instance can be shared across different threads. This avoids the use of synchronization for thread safety. Strings are implicitly thread-safe.
- Hashcode Caching: Since String is immutable, its hashcode is cached at the time of creation and it doesn’t need to be calculated again. This makes it a great candidate for the key in a Map and its processing is faster than other HashMap key objects. This is why String is the most widely used as HashMap keys.
- Security: 

<a name="2"/>

#### Understand and comment on "interfaceType-A obj = new classType-B()".
- both A & B should be in same hierarchy i.e. B must implement A
- only the methods available on LHS type (A) can be invoked on object obj
- This is highly useful when you want your code to be loosely coupled. For e.g. above line of code will follow with various method calls on obj object. In future, if you are not satisfied with the implementation in B, you can have another class C with different implementation (must also implement A) and change just one line in this code to "A obj = new C()" 

<a name="3"/>

#### Understand and comment on typecasting "A obj = (A)obj-from-interface-B".
- these statements are useful when you know that at runtime obj-from-interface-B would actually be an implementation (A) of interface B. E.g. B is one of the argument in a method like "public void doSomething(B obj-from-interface-B)" and it's used elsewhere like "doSomething(new A())"
- any method available in A can be invoked on the object obj

<a name="4"/>

#### Can superclass object be typecasted to its subclass (subclass may have additional methods?
Yes, it can be casted (explicit casting), however at runtime, the actual instance being passed must be of subclass type:
```
public void doX(TheSuperClass obj){
    TheSubClass obj1 = (TheSubClass)obj; //valid statement for compiletime
}
doX(new TheSubClass()) //runs properly
doX(new TheSuperClass()) //runtime error - ClassCastException
```

```
public class RunTimeCastDemo {
    //X is a supper class of Y and Z which are sibblings.
    public static void main(String args[]) {
        X x = new X();
        Y y = new Y();
        Z z = new Z();
        X xy = new Y(); // compiles ok (up the hierarchy)
        X xz = new Z(); // compiles ok (up the hierarchy)
        //Y yz = new Z();   incompatible type (siblings)
        //Y y1 = new X();   X is not a Y
        //Z z1 = new X();   X is not a Z
        X x1 = y; // compiles ok (y is subclass of X)
        X x2 = z; // compiles ok (z is subclass of X)
        Y y1 = (Y) x; // compiles ok but produces runtime error
        Z z1 = (Z) x; // compiles ok but produces runtime error
        Y y2 = (Y) x1; // compiles and runs ok (x1 is type Y)
        Z z2 = (Z) x2; // compiles and runs ok (x2 is type Z)
        //Y y3 = (Y) z;     inconvertible types (siblings)
        //Z z3 = (Z) y;     inconvertible types (siblings)
        Object o = z;
	Object o1 = (Y) o; // compiles ok but produces runtime error
    }
}
```

<a name="5"/>

#### If returnType is an interface, we return the object that implements that interface. In such scenario, does the return object loose state & behaviors that's not present in the interface? Can we call methods on object which does not come from the interface?
Since the returned object "is-a" mentioned-interface, the code is valid. The instance doesn't loose any of the state & variable, however those can not directly be invoked, without explicit casting. To make use of those state & variable, the returned instance must be typecasted to its actual class.

<a name="6"/>

#### If an interface is already in use, and you intend to add few methods, how would you do that?
Adding your new methods as abstract methods would break all its existing implementations, so is not advisable. Add your new methods as default methods or static methods. Default and/or static methods enable you to add new functionality to existing interfaces and ensure binary compatibility with code written for older versions of those interfaces.

<a name="7"/>

#### Why are we suggested to code to interfaces?
If you code to interfaces, on need basis you can easily switch implementations. Think of interfaces as a way to ensure that all its implementer will must have certain functionalities defined by the interface.

<a name="8"/>

#### Basic pillars of OOPs?
- Inheritance: one class is allowed to inherit the features (fields and methods) of another class. Terms like super-class, sub-class & re-usability are related to inheritance.
- Polymorphism: ability to differentiate between entities with the same name efficiently. This is done by Java with the help of the signature and declaration of these entities. Polymorphism in java is of mainly two types, overloading & overriding.
- Encapsulation: Wrapup data/functions as a unit (class) and expose through well defined function/interface. Encapsulation can be achieved by Declaring all the variables in the class as private and writing public methods in the class to set and get the values of variables.
- Abstraction: Hiding internal details and showing just the functionality. As part of abstraction only the essential details are displayed whereas the trivial or the non-essentials units are not displayed to the user. In java, abstraction is achieved by interfaces and abstract classes. 

<a name="9"/>

#### Anonymous classes?
A class that have no name is known as anonymous inner class in java. It should be used if your new class does not have much re-usability and it needs to override method of a class or an interface. Check e.g. below:
```
abstract class Person{  
    abstract void eat();  
}  
```
```
class TestAnonymousInner{  
    public static void main(String args[]){  
        Person p=new Person(){  
            void eat(){System.out.println("nice fruits");}  
        };  
        p.eat();  
    }  
}
```
In above example, we have not explicitly defined a new class but have just overridden the definition of a particular method from Person class. Underneath, compiler creates a new class that extends the Person class and then overrides the particular method. Compiler provides a random name to this class, which you can not know at compile time. Thus you can not define constructor for anonymous classes (not possible without knowing the class name). You can use the anonymous class, even when you do not want an explicit class to implement an interface.

```
interface Eatable{    
    void eat();  
}  
```
```
class TestAnnonymousInner1{  
    public static void main(String args[]){  
        Eatable e=new Eatable(){  
            public void eat(){System.out.println("nice fruits");}  
        };  
        e.eat();  
    }  
}  
```

<a name="10"/>

#### Lambda expressions?
Lambda expressions basically express instances of functional interfaces (An interface with single abstract method is called functional interface. An example is java.lang.Runnable). lambda expressions implement the only abstract function and therefore implement functional interfaces.
```
// A sample functional interface
interface FuncInterface { 
    void abstractFun(int x); 
  
    // A non-abstract (or default) function 
    default void normalFun() { 
        System.out.println("Hello"); 
    } 
} 
```
```
class Test { 
    public static void main(String args[]) { 
        // lambda expression to implement the functional interface 
        FuncInterface fobj = x -> System.out.println(2*x); 
  
        // This calls above lambda expression and prints 10. 
        fobj.abstractFun(5); 
    } 
} 
```
Example usage in forEach loop:
```
class Test { 
    public static void main(String args[]) { 
        ArrayList<Integer> arrL = new ArrayList<Integer>(); 
        arrL.add(1); 
        arrL.add(2); 
        arrL.add(3);
        arrL.add(4);  
  
        // Using lambda expression to print all elements 
        arrL.forEach(n -> System.out.println(n)); 
  
        // Using lambda expression to print even elements 
        arrL.forEach(n -> { if (n%2 == 0) System.out.println(n); }); 
    } 
} 
```
Syntax
```
Zero parameter:
    () -> System.out.println("Zero parameter lambda");

One parameter:
    (p) -> System.out.println("One parameter: " + p);
It is not mandatory to use parentheses, if the type of that variable can be inferred from the context

Multiple parameters :
    (p1, p2) -> System.out.println("Multiple parameters: " + p1 + ", " + p2);
```

Note: 
- that lambda expressions can only be used to implement functional interfaces.
- `n -> System.out.println(n)` can also be replaced with `System.out::println` due to the support to method reference in java
- a good article on lambda expression : www.baeldung.com/java-8-lambda-expressions-tips

<a name="11"/>

#### Enum?
An enum is a special "class" that represents a group of constants (unchangeable variables, like final variables). Its a special data type that enables for a variable to be a set of predefined constants. To create an enum, use the enum keyword (instead of class or interface), and separate the constants with a comma. Enum constants are always implicitly public, static and final. Since it is static, we can access it by using enum Name. Since it is final, we can’t create child enums. Note that they should be in uppercase letters:
```
enum Level {
  LOW,
  MEDIUM,
  HIGH
}
```

You can access enum constants with the dot syntax:
```
Level myVar = Level.MEDIUM; 
```
The enum type has a values() method, which returns an array of all enum constants. This method is useful when you want to loop through the constants of an enum:
```
for (Level myVar : Level.values()) {
  System.out.println(myVar);
}
```
Enums are used when we know all possible values (though it can change in long run) at compile time. Use enums when you have values that you know aren't going to change, like month days, days, colors, deck of cards, etc. Enum declaration can be done outside a Class or inside a Class but not inside a Method. 