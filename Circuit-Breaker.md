

# Resources
- https://www.voxxed.com/2016/10/breaking-circuits-with-javaslang/
- https://martinfowler.com/bliki/CircuitBreaker.html

# Libraries
- Hystrix
  - https://github.com/Netflix/Hystrix
- resilience4j - Resilience4j is a lightweight fault tolerance library inspired by Netflix Hystrix, but designed for Java 8 and functional programming. Lightweight, because the library only uses Vavr, which does not have any other external library dependencies.
  - https://github.com/resilience4j/resilience4j - light (depends only on vavr)
- https://github.com/jhalterman/failsafe
- deprecated
  - javaslang-circuitbreaker
    - javaslang was renamed to vavr: http://blog.vavr.io/refactoring-the-javaslang-organization/
    - redirects to resilience4j - https://github.com/javaslang/javaslang-circuitbreaker
