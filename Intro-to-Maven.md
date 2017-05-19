# Download
http://mirror.evowise.com/apache/maven/maven-3/3.5.0/binaries/apache-maven-3.5.0-bin.zip
# Install

## Windows
- don't forget to add `..\apache-maven\bin` to your PATH environment variable.

## WIP: Commands
- Windows
> cd \dev\apache-maven
> cd mvn-workspace
> dir ..\
> mvn archetype:generate
> dir
> mvn help:effective-pom
> cd ship1
> mvn help:effective-pom
> mvn test
> mvn clean
> mvn test
> mvn eclipse
> mvn eclipse:help
> mvn eclipse:eclipse
> mvn run
> mvn exec:java
> mvn exec:java -DmainClass=ro.dcsi.internship.App
> mvn exec:java -Dexec.mainClass=ro.dcsi.internship.App