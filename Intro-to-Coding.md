# Rules to follow when writing code:

1. Use principles as guide in unknown territory
2. The absolute needed libraries are:
   - junit - testing api
   - slf4j - logging api
   - logback - simple logging implementation
   - guava - google utilities
3. Careful on exception idioms
   - Never swallow an exception. If in doubt rethrow it.
   - [[Fail Fast]]