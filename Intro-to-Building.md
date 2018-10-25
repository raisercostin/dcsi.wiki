The patterns regarding software development projects related to building and deploying the software. There are several aspects that influence these: language, build tool, scm tool, scm provider, binary repository provider, docker repository provider.

# Dimensions

## Language & Runtime
### JVM: java, kotlin, scala
### javascript
### .net: c# #
### swift

## Build Tool

### maven
#### utilities
- Tag the current version in scm(git)
  `mvn scm:tag -Dtag=sample-v1.0`
#### sample files
`pom.xml`
```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<prerequisites>
		<maven>3.0.4</maven>
	</prerequisites>
```
### gradle
`build.xml`
### sbt (java&scala)
`build.sbt` or `*.sbt`
```
name := "namek-events"

version := "1.0"

scalaVersion := "2.11.8"

//utils:mine
libraryDependencies += "org.raisercostin" %% "jedi-io" % "0.58"
libraryDependencies += "org.raisercostin" % "raisercostin-commons" % "2.26"


//utils:test
libraryDependencies += "org.scalatest" %% "scalatest" % "3.0.4" % Test
libraryDependencies += "junit" % "junit" % "4.12" % Test

//utils:logging
libraryDependencies += "ch.qos.logback" % "logback-classic" % "1.2.3"

//utils:domains
libraryDependencies += "joda-time" % "joda-time" % "2.9.9" //- deprecated in java8. use java.time.*

resolvers += "raisercostin resolver" at "http://dl.bintray.com/raisercostin/maven"
resolvers += "sonatype-snapshoit" at "https://oss.sonatype.org/content/repositories/snapshots/"
```
`project/plugins.sbt` or `project/*.scala`
```
```
### ant (deprecated)
`build.xml`

## SCM (SourceControlManager) Tool
This tool needs to be configured to keep the history of the files.

### git
#### `.gitignore`
```
target\
```

#### maven's `pom.xml`
```
<project>
...
    <scm>
	    <connection>scm:git:${git.url}.git</connection>
        <developerConnection>scm:git:${git.url}.git</developerConnection>
    	<url>${git.url}</url>
    	<tag>${project.artifactId}-${project.version}</tag>
    </scm>
...
	<properties>
		<git.userOrGroup>revomatico/all</git.userOrGroup>
		<git.repo>${project.artifactId}</git.repo>
		<git.host>TBD-HOST</git.host>
		<git.url>https://${git.host}/${git.userOrGroup}/${git.repo}</git.url>
	</properties>
...
</project>
```
### svn (deprecated)
### csv (deprecated)

## SCM (SourceControlManager) Provider

### github - public/private
```
<project>
...
	<properties>
		<git.userOrGroup>raisercostin</git.userOrGroup>
		<git.host>github.com</git.host>
	</properties>
...
</project>
```
### gitlab - public/private
```
<project>
...
	<properties>
		<git.userOrGroup>raisercostin</git.userOrGroup>
		<git.host>gitlab.com</git.host>
	</properties>
...
</project>
```
### bitbucket - public/private
```
<project>
...
	<properties>
		<git.userOrGroup>raisercostin</git.userOrGroup>
		<git.host>bitbucket.org</git.host>
	</properties>
...
</project>
```
### local file - private
### local dropbox - private
## Binary Distribution
### bintray
```
<properties>
    <dist.url>https://api.bintray.com/maven/${bintray.user}/${bintray.repo}/${bintray.package}</dist.url>
    <dist.release.url>${dist.url}/releases/</dist.release.url>
    <dist.snapshot.url>${dist.url}/snapshots/</dist.snapshot.url>
    <dist.site.url>${dist.url}/sites/${project.groupId}-${project.artifactId}-${project.version}</dist.site.url>
</properties>
```
### svn over webdav
```
<properties>
    <dist.url>dav:http://raisercostin2.synology.me:15005/repos/maven2</dist.url>
    <dist.release.url>${dist.url}/releases/</dist.release.url>
    <dist.snapshot.url>${dist.url}/snapshots/</dist.snapshot.url>
    <dist.site.url>${dist.url}/sites/${project.groupId}-${project.artifactId}-${project.version}</dist.site.url>
</properties>
```
### maven & private webdav in svn
```
<project>
    ...
    <distributionManagement>
        <repository>
            <id>${org}-private-maven-releases</id>
            <url>${dist.release.url}</url>
        </repository>
        <snapshotRepository>
            <id>${org}-private-maven2-snapshots</id>
            <url>${dist.snapshot.url}</url>
            <uniqueVersion>false</uniqueVersion>
        </snapshotRepository>
        <site>
            <id>${org}-private-maven2-sites</id>
            <url>${dist.site.url}</url>
        </site>
    </distributionManagement>
    ...
</project>
```
## CI Tool
### gocd
### jenkins
### travis
`.travis-ci.yml`:
```
cache:
  directories:
  - $HOME/.m2

language: java

jdk:
  - oraclejdk8

install: mvn install --show-version -DskipTests=true  --errors --batch-mode
#script: mvn test --batch-mode -DskipTests=true
script: mvn test --batch-mode

notifications:
  email:
    recipients:
      - raisercostin@gmail.com
    on_success: always # default: change
    on_failure: always # default: always

branches:
  only:
  - team/ship4
  - master
```

## Docker build
### hub.docker.com - public
### hub.docker.com - private
### internal private registry
### local registry

# Samples
- maven, git, bitbucket, binary dist via webdav over svn
  - https://bitbucket.org/raisercostin/parsing/src/master/pom.xml
