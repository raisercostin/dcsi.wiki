[![Download](https://img.shields.io/badge/page-idiomjava-red.svg)](label~JavaIdiom)

## Rules

* [[idiom:Throw Early Catch Late]] - (thanks [[About Lucian]])
* [[principle~Fail Fast]]
* Don't use [[Checked Exceptions]] as they are breaking encapsulation. A lot of calling points will know about the Checked Exception. Replace with
```
}catch(CheckedException e){
  throw new RuntimeException("optional additional details",e);
  //throw new RuntimeException(e);
  //Never use: throw new RuntimeException("message"); as this swallows the original exception.
}
```

## Resources
Study more here
- https://stackoverflow.com/questions/729379/why-not-use-exceptions-as-regular-flow-of-control
- https://medium.com/@johnmcclean/when-functional-try-outperforms-try-catch-c44e83ec7939
- Checked exceptions are bad: http://www.yegor256.com/2015/07/28/checked-vs-unchecked-exceptions.html
- https://github.com/google/guava/wiki/Why-we-deprecated-Throwables.propagate
- https://blog.jooq.org/2012/09/14/throw-checked-exceptions-like-runtime-exceptions-in-java/