# [Creating and Destroying Objects](https://github.com/gustavogois/bkeffectivejava3rdedition/wiki/Creating-and-Destroying-Objects)

## [ITEM 1: CONSIDER STATIC FACTORY METHODS INSTEAD OF CONSTRUCTORS](https://github.com/gustavogois/bkeffectivejava3rdedition/wiki/1)

- One advantage of static factory methods is that, unlike constructors, they have names.
- A second advantage of static factory methods is that, unlike constructors, they are not required to create a new object each time they’re invoked.
- A third advantage of static factory methods is that, unlike constructors, they can return an object of any subtype of their return type.
- A fourth advantage of static factories is that the class of the returned object can vary from call to call as a function of the input parameters.
- A fifth advantage of static factories is that the class of the returned object need not exist when the class containing the method is written.
- The main limitation of providing only static factory methods is that classes without public or protected constructors cannot be subclassed.
- A second shortcoming of static factory methods is that they are hard for programmers to find.

## [2. CONSIDER A BUILDER WHEN FACED WITH MANY CONSTRUCTOR PARAMETERS](https://github.com/gustavogois/bkeffectivejava3rdedition/wiki/2)

Static factories and constructors share a limitation: they do not scale well to large numbers of optional parameters. Luckily, there is a third alternative that combines the safety of the telescoping constructor pattern with the readability of the JavaBeans pattern. It is a form of the Builder pattern [Gamma95]. Instead of making the desired object directly, the client calls a constructor (or static factory) with all of the required parameters and gets a builder object. Then the client calls setter-like methods on the builder object to set each optional parameter of interest. Finally, the client calls a parameterless build method to generate the object, which is typically immutable. The builder is typically a static member class (Item 24) of the class it builds.

The Builder pattern is well suited to class hierarchies. Use a parallel hierarchy of builders, each nested in the corresponding class. Abstract classes have abstract builders; concrete classes have concrete builders.

A minor advantage of builders over constructors is that builders can have multiple varargs parameters because each parameter is specified in its own method. Alternatively, builders can aggregate the parameters passed into multiple calls to a method into a single field, as demonstrated in the addTopping method earlier.

The Builder pattern is quite flexible. A single builder can be used repeatedly to build multiple objects. The parameters of the builder can be tweaked between invocations of the build method to vary the objects that are created. A builder can fill in some fields automatically upon object creation, such as a serial number that increases each time an object is created.

The Builder pattern has disadvantages as well. In order to create an object, you must first create its builder. While the cost of creating this builder is unlikely to be noticeable in practice, it could be a problem in performance-critical situations. Also, the Builder pattern is more verbose than the telescoping constructor pattern, so it should be used only if there are enough parameters to make it worthwhile, say four or more. 

**In summary, the Builder pattern is a good choice when designing classes whose constructors or static factories would have more than a handful of parameters, especially if many of the parameters are optional or of identical type.** Client code is much easier to read and write with builders than with telescoping constructors, and builders are much safer than JavaBeans.

## [ITEM 3: ENFORCE THE SINGLETON PROPERTY WITH A PRIVATE CONSTRUCTOR OR AN ENUM TYPE](https://github.com/gustavogois/bkeffectivejava3rdedition/wiki/3)

A singleton is simply a class that is instantiated exactly once [Gamma95]. 

Making a class a singleton can make it difficult to test its clients because it’s impossible to substitute a mock implementation for a singleton unless it implements an interface that serves as its type.

There are two common ways to implement singletons. Both are based on keeping the constructor private and exporting a public static member to provide access to the sole instance. A third way to implement a singleton is to declare a single-element enum. This approach may feel a bit unnatural, but **a single-element enum type is often the best way to implement a singleton.**

## [Item 4: ENFORCE NONINSTANTIABILITY WITH A PRIVATE CONSTRUCTOR](https://github.com/gustavogois/bkeffectivejava3rdedition/wiki/4)

Occasionally you’ll want to write a class that is just a grouping of static methods and static fields. Such utility classes were not designed to be instantiated: an instance would be nonsensical. In the absence of explicit constructors, however, the compiler provides a public, parameterless default constructor. To a user, this constructor is indistinguishable from any other. It is not uncommon to see unintentionally instantiable classes in published APIs.

There is, however, a simple idiom to ensure noninstantiability. A default constructor is generated only if a class contains no explicit constructors, so a class can be made noninstantiable by including a private constructor.

## [5: PREFER DEPENDENCY INJECTION TO HARDWIRING RESOURCES](https://github.com/gustavogois/bkeffectivejava3rdedition/wiki/5)

In summary, do not use a singleton or static utility class to implement a class that depends on one or more underlying resources whose behavior affects that of the class, and do not have the class create these resources directly. Instead, pass the resources, or factories to create them, into the constructor (or static factory or builder). This practice, known as dependency injection, will greatly enhance the flexibility, reusability, and testability of a class.

## [6: AVOID CREATING UNNECESSARY OBJECTS](https://github.com/gustavogois/bkeffectivejava3rdedition/wiki/6)