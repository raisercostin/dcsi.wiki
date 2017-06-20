# Concepts

- Maven Project Layout
  - [Introduction to the Standard Directory Layout](https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html)
- [[Convention Over Configuration]]
- artifacts (libraries, sources, docs, pom, metadata) - [sample](http://central.maven.org/maven2/junit/junit/4.12/)
  - library unique id
  - library dependencies
  - repositories
  - [[Transitive Dependencies]]
- declarative build tool
  - pom sample - http://central.maven.org/maven2/junit/junit/4.12/junit-4.12.pom
  - pom reference
- actions
  - phases
  - plugins
## Advantages
- manage integration with IDE: where are sources, dependencies, ...
- automatic download of libraries, sources
- no scm (git) pollution with binary files
- manage transitive dependencies
- manage integration with build servers: Jenkins needed for [[Continuous Integration]]

# FAQ
1. Where to find libraries?
   - Use **mvnrepository** to find libraries and versions - https://mvnrepository.com/artifact/junit/junit/4.12
   - See lib.jar, lib-sources.jar and lib.pom http://central.maven.org/maven2/junit/junit/4.12/
2. No compiler on `mvn compile`
   - Check if maven can access your java compiler: `javac -version`
   - See [[Config Java Tools]]

# Download
https://maven.apache.org/download.cgi

http://mirror.evowise.com/apache/maven/maven-3/3.5.0/binaries/apache-maven-3.5.0-bin.zip

# Install

## Windows
- don't forget to add `..\apache-maven\bin` to your PATH environment variable.

## Ubuntu
- `sudo apt-get update`
- `sudo apt-get install maven`

# Usage
## Create sample java maven project

```
mvn archetype:generate
> template: maven-archetype-quickstart
> version: 1.1
> groupId: ro.dcsi.internship
> artifactId: usersync
> version: 1.0-SNAPSHOT
> package: ro.dcsi.internship
```

## Others
- Windows
```
cd \dev\apache-maven
cd mvn-workspace
dir ..\
mvn archetype:generate
dir
mvn help:effective-pom
cd ship1
mvn help:effective-pom
mvn test
mvn clean
mvn test
mvn eclipse
mvn eclipse:help
mvn eclipse:eclipse
mvn run
mvn exec:java -Dexec.mainClass=ro.dcsi.internship.App
```
