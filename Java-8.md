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