These problems are the worst kind: are hard to debug, understood and solve. To attack them you should understand some concepts like: multi-threading, parallelism, threads, thread locals, race conditions, locks, deadlocks, live-locks, thread safety, concurrency,  mutex, test-and-set, semaphores, barrier, locks, latches, monitors, critical sections, rendezvous, actors, atomic operations, exclusion zone, immutability, mutual exclusion, re-entrancy, pessimistic lock, optimistic lock, transactions, isolation level, ACID, deterministic and non-deterministic algorithms, synchronous/asynchronous operations, sync/async blocks, handlers, callbacks, Futures, Promises, Streams, ReactiveStreams.

# Resources
- https://en.wikipedia.org/wiki/Thread_safety
- What every systems programmer should know about concurrency - https://assets.bitbashing.io/papers/concurrency-primer.pdf
- https://en.wikipedia.org/wiki/Concurrency_control
- https://en.wikipedia.org/wiki/Deterministic_algorithm

## Java
- https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/package-summary.html
- https://www.javaworld.com/article/2076747/core-java/design-for-thread-safety.html
- how to properly stop a thread (by not using the deprecated stop method)
  - https://docs.oracle.com/javase/1.5.0/docs/guide/misc/threadPrimitiveDeprecation.html
  - https://www.javaspecialists.eu/archive/Issue056.html
  - https://stackoverflow.com/questions/23317332/alternate-to-thread-stop-in-java-8