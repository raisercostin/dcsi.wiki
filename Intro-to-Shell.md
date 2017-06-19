- http://mywiki.wooledge.org/BashPitfalls
- see [[Config Java Tools]]

# Environment concepts

## Environment variables
- Read first
	- [[https://en.wikipedia.org/wiki/Environment_variable]]
	- [[https://en.wikipedia.org/wiki/Path_(computing)]]
- Many programs use a so called **HOME** variable, like:
	- `JAVA_HOME` for JDK or JRE
	- `M2_HOME` for Maven
- The format of a HOME variable:
`MY_HOME=InstallDir`
example
	- windows `JAVA_HOME=C:\Program Files\Java\jdk1.8.0_131`
	- linux `JAVA_HOME=/usr/local/jdk1.8.0_131`
- To use binaries from those homes, add them to the special **PATH** variable. The binaries are usually in a `bin` directory
	- windows `set PATH=%JAVA_HOME%\bin;%PATH%`
	- linux/macos `export PATH=$JAVA_HOME/bin:%PATH%`
- Variables changes DO NOT (this is by design) propagate for running programs, so they should be restarted
