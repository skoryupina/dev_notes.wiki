# Streams API – creating infinite streams with iterate and generate methods
## Infinite Streams
A stream can go on generating/producing values forever. Java 8 Streams API provides two static methods in the Stream interface for creating infinite streams:` Stream.iterate()` and `Stream.generate()`.
Infinite streams need to be limited to a finite number using `Stream.limit()` method().
### Stream.iterate()
`static<T> Stream<T> iterate(final T seed, final UnaryOperator<T> f)`
Method works as algebraic function `f(x)`.
The method returns seed element itself for the first step.
2nd - `f(seed-value)`
3rd - `f(f(seed-value))`
```
import java.util.stream.Stream;
public class InfiniteStreams {
  public static void main(String args[]){
    Stream.iterate(2, (Integer n) -> n*n)
          .limit(5)
          .forEach(System.out::println);
  }
}
```
### Stream.generate
Method generates an infinite stream of elements by repeatedly invoking a Supplier Dunctional Interface instance passed to as an input parameter. 
`static<T> Stream<T> generate(Supplier<T> s)`
```
import java.util.stream.Stream;
public class InfiniteStreams {
  public static void main(String args[]) {
    Stream.generate(Math::random)
        .limit(5)
        .forEach(System.out::println);
  }
}
```
## Java 8’s Stream.peek() method
`Stream<T> peek(Consumer<? super T> action);`
It has been put as a part of Streams API to provide a method for debugging the Stream elements as they flow from one pipelined operation to another. The `Stream.peek()` method's objective is literally to peek at the contents of the Stream.
The Consumer logic can be implements as per the specific debugging requirements to debug/log/print the elements.

It is the only method which allows you to consume the elements of a Stream as an intermediate operation. It also provides the guarantee of non-interference (not end the processing of the stream, not modifying the stream). Other methods which allow using a Consumer instance to act on the elements of a stream, such as `forEach()`method or` collect()` method are all terminal operations.

```
package com.javabrahman.java8.streams;
import java.util.stream.Stream;
public class PeekingInStreams {
  public static void main(String args[]) {
    Stream.iterate(1, (Integer n) -> n + 1)
      .peek(n -> System.out.println("number generated: - " + n))
      .filter(n -> (n % 2 == 0))
      .peek(n -> System.out.println("Even number filter passed for - " + n))
      .limit(5)
      .count();
  }
}
```
## Executing Streams in Parallel
Useful [source](https://docs.oracle.com/javase/tutorial/collections/streams/parallelism.html)

When a stream executes in parallel, the Java runtime partitions the stream into multiple substreams. Aggregate operations iterate over and process these substreams in parallel and then combine the results.
When you create a stream, it is always a serial stream unless otherwise specified. 
To create a parallel stream, invoke the operation `Collection.parallelStream`. Alternatively, invoke the operation `BaseStream.parallel`. For example, the following statement calculates the average age of all male members in parallel:
```
double average = roster
    .parallelStream()
    .filter(p -> p.getGender() == Person.Sex.MALE)
    .mapToInt(Person::getAge)
    .average()
    .getAsDouble();
```
