[![Download](https://img.shields.io/badge/page-idiomjava-red.svg)](label~JavaIdiom)

## Rules

* [[idiom:Throw Early Catch Late]] - (thanks [[About Lucian]])
* [[principle~Fail Fast]]
* Don't use [[Checked Exceptions]] as they are breaking encapsulation. A lot of calling points will know about the Checked Exception.

# Solutions
## Wrap In RuntimeException
```
}catch(CheckedException e){
  throw new RuntimeException("optional additional details",e);
  //throw new RuntimeException(e);
  //Never use: throw new RuntimeException("message"); as this swallows the original exception.
}
```

## Wrap in your WrapperRuntimeException

## Nowrap but pretend that is RuntimeException
```
public class CheckedExceptions {
  public static RuntimeException wrap(Throwable e) {
    return CheckedExceptions.<RuntimeException>doThrow0(e);
  }

  @SuppressWarnings("unchecked")
  private static <E extends Exception> RuntimeException doThrow0(Throwable e) throws E {
    throw (E) e;
  }
}
```

## Resources
Study more here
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