# Chapter 2. Creating and Destroying Objects

- When and how to create them
- when and how to avoid creating them
- how to ensure they are destroyed in a timely manner
- how to manage any cleanup actions that must precede their destruction.

## ITEM 1: CONSIDER STATIC FACTORY METHODS INSTEAD OF CONSTRUCTORS

A class can provide a public static factory method, which is simply a static method that returns an instance of the class.

Example: ```Boolean``` (the boxed primitive class for boolean). This method translates a boolean primitive value into a Boolean object reference:

```
public static Boolean valueOf(boolean b) {
    return b ? Boolean.TRUE : Boolean.FALSE;
}
```

A class can provide its clients with static factory methods instead of, or in addition to, public constructors. Providing a static factory method instead of a public constructor has both advantages and disadvantages.

**One advantage of static factory methods is that, unlike constructors, they have names.** A static factory with a well-chosen name is easier to use and the resulting client code easier to read. For example, the constructor ```BigInteger(int, int, Random)```, which returns a ```BigInteger``` that is probably prime, would have been better expressed as a static factory method named ```BigInteger.probablePrime```. (This method was added in Java 4.)

A class can have only a single constructor with a given signature. Programmers have been known to get around this restriction by providing two constructors whose parameter lists differ only in the order of their parameter types. This is a really bad idea. The user of such an API will never be able to remember which constructor is which and will end up calling the wrong one by mistake. People reading code that uses these constructors will not know what the code does without referring to the class documentation.

**A second advantage of static factory methods is that, unlike constructors, they are not required to create a new object each time they’re invoked.** This allows immutable classes (Item 17) to use preconstructed instances, or to cache instances as they’re constructed, and dispense them repeatedly to avoid creating unnecessary duplicate objects. The Boolean.valueOf(boolean) method illustrates this technique: it never creates an object.