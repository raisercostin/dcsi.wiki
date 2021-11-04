# Database refactoring steps
- Every refactoring step should be reversible or with low cost of failure. This can be achieved if the Open Closed Principle [[Principles]] is respected: the database is open for extensions (adding tables, columns) and closed for modifications (renaming and deleting tables, columns). Alters are more complex.
- Usually a safe delete is done in the following steps
  - pseudo delete by rename
    - rename column - in case of issue the rename can be reverted with almost no penalty cost.
    - also alter the column to have default values inserted since the code will not know that the column exists anymore, you also want to be able to do the revert so the column need a value
  - real delete
    - the code already executed and didn't noticed (issues) that the column doesn't have the old name


# Resources
- Articles
  - https://www.martinfowler.com/articles/evodb.html
- Books
  - https://martinfowler.com/books/refactoringDatabases.html
- Java tools
  - flyway - https://flywaydb.org/
     - https://www.baeldung.com/database-migrations-with-flyway
  - liquibase - https://www.liquibase.org/
  - carbonfive - https://blog.carbonfive.com/introducing-java-db-migrations/
  - spring - https://docs.spring.io/spring-boot/docs/2.1.1.RELEASE/reference/html/howto-database-initialization.html