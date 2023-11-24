# 2023-11-24
Principles/rules related to exceptions:
- exceptions should only show unexpected behavior
  - try not to use them as control flow
  - when you see one in the log (stacktrace) this means that the executed code wasn't reviewed by a developer. unexpected situation.
- don't throw information -> in order to fix them
  - place where exception was thrown + context + state (in non pure functions, very complex in multi-threading code)
  - to be able to reproduce the problem in investigation


# 202X

[![Download](https://img.shields.io/badge/page-idiomjava-red.svg)](label~JavaIdiom)

## Rules

* [[idiom:Throw Early Catch Late]] - (thanks [[About Lucian]])
* [[principle~Fail Fast]]
* Don't use [[Checked Exceptions]] as they are breaking encapsulation. A lot of calling points will know about the Checked Exception.
* use result, either, option like in https://dev.to/siy/consistent-error-propagation-and-handling-in-java-158j

# Solutions
## 1. Wrap In RuntimeException
```
}catch(CheckedException e){
  throw new RuntimeException("optional additional details",e);
  //throw new RuntimeException(e);
  //Never use: throw new RuntimeException("message"); as this swallows the original exception.
}
```

## 2. Wrap in your WrapperRuntimeException
```
public class WrappedException extends RuntimeException {
  private static final long serialVersionUID = 8487387896248920515L;
  public WrappedException() {
    super();
  }
  public WrappedException(String message, Throwable cause, boolean enableSuppression, boolean writableStackTrace) {
    super(message, cause, enableSuppression, writableStackTrace);
  }
  public WrappedException(String message, Throwable cause) {
    super(message, cause);
  }
  public WrappedException(String message) {
    super(message);
  }
  public WrappedException(Throwable cause) {
    super(cause);
  }
}
```
## 3. Nowrap using apache commons

> Throw a checked exception without adding the exception to the throws clause of the calling method. This method prevents throws clause pollution and reduces the clutter of "Caused by" exceptions in the stacktrace.
> 
> The use of this technique may be controversial, but exceedingly useful to library developers.
> 
> This is an alternative to the more conservative approach of wrapping the checked exception in a RuntimeException.
> 
> One downside to using this approach is that the java compiler will not allow invoking code to specify a checked exception in a catch clause unless there is some code path within the try block that has invoked a method declared with that checked exception. If the invoking site wishes to catch the shaded checked exception, it must either invoke the shaded code through a method re-declaring the desired checked exception, or catch Exception and use the instanceof operator. Either of these techniques are required when interacting with non-java jvm code such as Jython, Scala, or Groovy, since these languages do not consider any exceptions as checked.

```
try {
  return invocation(); // throws IOException which is a CheckedException
} catch (Exception e) {
  // propagates a checked exception
  return org.apache.commons.lang3.exception.ExceptionUtils.rethrow(e);
}
```

## 4. Custom made
### Usage
1. Convert from Callable (that throws CheckedException) to Supplier (that doesn't declare any throws)
   ```
   return () -> ExceptionUtils.nowrap(()->sup2.call());
   ```
2. NoWrap Checked Exception
   ```
   try{
     throw new IOException();
   }catch(IOException e){
     throw ExceptionUtils.nowrap(e);
   }
   ```
3. Wrap Checked Exception in RuntimeException
   ```
   try{
     throw new IOException();
   }catch(IOException e){
     throw ExceptionUtils.wrap(e);
   }
   ```
4. NoWrap Checked Exception as result
   ```
   try{
     throw new IOException();
   }catch(IOException e){
     return ExceptionUtils.rethrowNowrap(e);
   }
   ```
5. Wrap Checked Exception as result
   ```
   try{
     throw new IOException();
   }catch(IOException e){
     return ExceptionUtils.rethrowWrap(e);
   }
   ```

### Utility
```
package org.jedio;

//Copied from apache-commons ExceptionUtils
public class ExceptionUtils {
  public static <R> R rethrowNowrap(final Throwable throwable) {
    return ExceptionUtils.<R, RuntimeException>sneakyThrow(throwable);
  }

  public static <R> R rethrowWrap(final Throwable throwable) {
    throw new RuntimeException(throwable);
  }

  public static <R extends RuntimeException> R nowrap(final Throwable throwable) {
    return ExceptionUtils.<R, RuntimeException>sneakyThrow(throwable);
  }

  public static <R extends RuntimeException> R wrap(final Throwable throwable) {
    throw new RuntimeException(throwable);
  }

  @FunctionalInterface
  public static interface MyCheckedException<R> {
    R apply() throws Throwable;
  }

  public static <T> T nowrap(MyCheckedException<T> function) {
    try {
      return function.apply();
    } catch (Throwable e) {
      throw org.jedio.ExceptionUtils.nowrap(e);
    }
  }

  @SuppressWarnings("unchecked")
  // DEV-NOTE: we do not plan to expose this as public API
  // claim that the typeErasure invocation throws a RuntimeException
  private static <R, T extends Throwable> R sneakyThrow(final Throwable throwable) throws T {
    throw (T) throwable;
  }
}
```

## Resources
Study more here
- http://wiki.c2.com/?ExceptionPatterns
- https://www.loggly.com/blog/logging-exceptions-in-java/
- https://stackoverflow.com/questions/729379/why-not-use-exceptions-as-regular-flow-of-control
- https://medium.com/@johnmcclean/when-functional-try-outperforms-try-catch-c44e83ec7939
- Checked exceptions are bad: http://www.yegor256.com/2015/07/28/checked-vs-unchecked-exceptions.html
- https://blog.jooq.org/2012/09/14/throw-checked-exceptions-like-runtime-exceptions-in-java/
- http://learningviacode.blogspot.com/2013/06/exceptionutils.html
- guava
  - https://github.com/google/guava/wiki/Why-we-deprecated-Throwables.propagate
  - https://github.com/google/guava/wiki/ThrowablesExplained
  - https://andreabergia.com/guava-tips-throwables/
- apache commons
  - docs-3.9 - http://commons.apache.org/proper/commons-lang/javadocs/api-release/org/apache/commons/lang3/exception/ExceptionUtils.html
  - src-3.9 - https://github.com/apache/commons-lang/blob/master/src/main/java/org/apache/commons/lang3/exception/ExceptionUtils.java
- https://dzone.com/articles/fixing-7-common-java-exception-handling-mistakes
- https://stackify.com/best-practices-exceptions-java/