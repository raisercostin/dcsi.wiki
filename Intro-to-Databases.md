# Concepts & Notions
- Relational vs Non Relational Databases
  - Relational
    - standard sql
    - extensions
      - stored procedures
  - Non Relational - see https://martinfowler.com/tags/noSQL.html
    - document
    - key-value
    - graph
- ORM - Object Relational Mapping
- impedance mismatch
- session
- transactions
  - database
  - JPA
    - JPA-2.2 - 2017 - https://download.oracle.com/otndocs/jcp/persistence-2_2-mrel-eval-spec/index.html
  - JTA - cross transactional
- isolation level
- see [[Intro to Resource Pooling]]
  - connection pooling
- Database Migrations
  - Liquibase
    - works also via spring
  - Flyway - https://flywaydb.org/
    - works also via spring
  - Carbon5 - old
  - Evolutions - from playframework 
    - https://www.playframework.com/documentation/2.8.x/Evolutions
- Poliglot database
- Database refactoring techniques
- Profiling database
- Rapid prototyping
  - h2
    - in memory
    - file
- CRUD
- upsert operation - insert or update

# Database clients
- Simple
  - jdbc - low level connection
  - spring templates - better error handling
    - simple - https://www.baeldung.com/spring-jdbc-jdbctemplate
    - named templates
- NORM - Not ORM
  - Exposed - Kotlin SQL Framework
    - https://github.com/JetBrains/Exposed
  - Slick - scala
    - https://scala-slick.org/doc/3.3.3/gettingstarted.html#hello-slick
  - Anorm - scala
    - https://playframework.github.io/anorm/
    - https://github.com/playframework/anorm
- ORM
  - JPA
    - CONS
      - Hibernate deletes by first fetching entire object - https://stackoverflow.com/questions/13210638/hibernate-delete-query
  - Hibernate - extension of JPA
  - ebean
    - https://github.com/ebean-orm/ebean
    - https://ebean.io
    - a fork with avaje ebeanorm - https://mvnrepository.com/artifact/org.avaje.ebeanorm/avaje-ebeanorm/8.1.1

# Databases
- postgres
  - upsert 
    - https://www.postgresql.org/docs/9.5/sql-insert.html#SQL-ON-CONFLICT

# Resources
- http://www.h2database.com/html/cheatSheet.html
