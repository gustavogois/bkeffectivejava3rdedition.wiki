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