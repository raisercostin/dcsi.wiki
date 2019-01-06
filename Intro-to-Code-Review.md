# Intro to Code Review

- CR1: An exception should be handled only once. Don't log it and throw again.
- CR2: Don't swallow exception. At least log it at trace level
  - java: Worst case scenario for handling is `logger.trace("Swallowed error",ex);`
- CR3: Don't convert an exception to a message and lose the stacktrace
