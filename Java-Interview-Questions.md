{:toc}

# What’s the difference between String, StringBuffer andStringBuilder?

String is an immutable class. In older JDK’s the recommendation when programmatically building a String was to use StringBuffer since this was optimized to concatenate multiple Strings together. However, the methods on StringBuffer were marked as sychronized, which meant that there was a performance penalty, hence StringBuilder was introduced to provide a non-synchronized way to efficiently concatenate and modify Strings.

# What is the difference between final, finalize and finally?

final is a Java keyword used to indicate that either a method can not be override in a subclass, or a class can not be extended or a field can not be modified. finalize is a method that gets called on an instance of an Object when it is garbage collected.finally is a Java keyword used in exception handling to indicate a block of code that should always be run whether an exception is thrown or not.

# What’s the difference between a ClassNotFoundException and NoClassDefFoundError?

A ClassNotFoundException means the class file for a requested class is not on the classpath of the application. A NoClassDefFoundErrormeans that the class file existed at runtime, but for some reason the class could not be turned into a Class definition. A common cause is an exception being thrown in static initialization blocks.

# Why isn’t String‘s .length() accurate?

It isn’t accurate because it will only account for the number of characters within the String. In other words, it will fail to account for code points outside of what is called the BMP (Basic Multilingual Plane), that is, code points with a value of U+10000 or greater.

The reason is historical: when Java was first defined, one of its goal was to treat all text as Unicode; but at this time, Unicode did not define code points outside of the BMP. By the time Unicode defined such code points, it was too late for char to be changed.

This means that code points outside the BMP are represented with two chars in Java, in what is called a surrogate pair. Technically, a char in Java is a UTF-16 code unit.

The correct way to count the real numbers of characters within a String, i.e. the number of code points, is either:

```js
someString.codePointCount(0, someString.length())
```
or, with Java 8:
```js
someString.codePoints().count()
```

# Given two double values d1, d2, why isn’t it reliable to test their equality using:
```js
d1 == d2
```

Because of Double.NaN (literally: “Not a Number”).

This code:
```js
final double d1 = Double.NaN;
final double d2 = Double.NaN;

System.out.println(d1 == d2);
```

will print false.

The most accurate way to tell whether two double values are equal to one another is to use Double.compare() and test against 0, as in:
```js
System.out.println(Double.compare(d1, d2) == 0);
```

# What is the problem with this code:
```js
final byte[] bytes = someString.getBytes();
```

There are, in fact, two problems:

* the code relies on the default Charset of the JVM;
* it supposes that this default Charset can handle all characters.
While the second problem is rarely a concern, the first certainly is a concern.

For instance, in most Windows installations, the default charset is CP1252; but on Linux installations, the default charset will be UTF-8.

As such, such a simple string as “é” will give a different result for this operation depending on whether this code is run on Windows or Linux.

The solution is to always specify a Charset, as in, for instance:
```js
final byte[] bytes = someString.getBytes(StandardCharsets.UTF_8);
```

# What is the contract between equals and hashCode of an object?

The only obligation is that for any objects o1 and o2 then if o1.equals(o2) is true then o1.hashCode() == o2.hashCode() is true.

Note that this relationship goes only one way: for any o1, o2 of some class C, where none of o1 and o2 are null, then it can happen that o1.hashCode() == o2.hashCode() is true BUT o1.equals(o2) is false.

# Can an enum be extended?

No. Enum types are final by design.

# How threadsafe is enum in Java?

Creation of an enum is guaranteed to be threadsafe. However, the methods on an enum type are not necessarily threadsafe

# How does the JVM handle storing local variables vs storing objects?

Objects are stored on the heap.
Variables are a reference to the object.
Local variables are stored on the stack.

# Identify the problem in the below code:

```js
public class Foo {
    public Foo() {
        doSomething();
    }

    public void doSomething() {
        System.out.println("do something acceptable");
    }
}

public class Bar extends Foo {
    public void doSomething() {
        System.out.println("yolo");
        Zoom zoom = new Zoom(this); 
    }
}
```

Classic example for escaping references.

When an object of Bar is created, the super constructor in Foo gets called first, which in turn calls the ‘overridden’ doSomething method.
The doSomething method passes the this instance to the class Zoom. Zoom now can use the ‘this‘ instance before it is created entirely. BAD!!!

# What is difference between HashMap and ConcurrentHashMap?

ConcurrentHashMap is thread-safe that is the code can be accessed by single thread at a time while HashMap is not thread-safe. ConcurrentHashMap does not allow NULL keys while HashMap allows it.

# What is the marker interface in Java?	

The marker interface in Java is an interfaces with no field or methods. In other words, it an empty interface in java is called a marker interface. An example of a marker interface is a Serializable, Clonable and Remote interface. These are used to indicate something to the compiler or JVM.

# How are Annotations better than a Marker Interfaces?	

They let you achieve the same purpose of conveying metadata about the class to its consumers without creating a separate type for it. Annotations are more powerful, too, letting programmers pass more sophisticated information to classes that “consume” it.

# What are checked and unchecked exceptions? When do you use them?

A checked exception is an exception that must be catch, they are checked by the compiler. An unchecked exception is mostly runtime exception, and is not required to be catch. In general, use checked exception when the situation is recoverable (retry, display reasonable error message).

# int a = 1L; Won’t compile and int b = 0; b += 1L; compiles fine. Why ?

When you do +=, that’s a compound statement and the compiler internally casts it. Whereas in the first case, the compiler straightaway shouts at you since it is a direct statement.

Overall, beginners are often confused about the compiler behavior and statement types, so questions like this will test their grasp of these concepts.

# Give real world examples of when to use an ArrayList and when to use LinkedList

ArrayList is preferred when there are more get(int), or when search operations need to be performed as every search operation runtime is O(1).

If an application requires more insert(int) and delete(int) operations, then LinkedList is preferred, as LinkedList does not need to maintain back and forth to preserve continued indices as arraylist does.

# What is the difference between an Iterator and a ListIterator ? 

We can only use ListIterator to traverse Lists, and we cannot traverse a Set using ListIterator.

What’s more, we can only traverse in a forward direction using Iterators. Using ListIterator, we can traverse a List in both the directions (forward and backward).

We cannot obtain indexes while using Iterator. We can obtain indexes at any point of time while traversing a list using ListIterator. The methods nextIndex() and previousIndex() are used for this purpose.

