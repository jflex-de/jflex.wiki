# How to generate the site for the maven-jflex-plugin

1. Export `JAVA_HOME`
    * Mac OS: `export JAVA_HOME=$(/usr/libexec/java_home -v 1.7)`
2. Install packages with `mvn install`. This is required, because Maven doesn't do inter-module dependencies and will otherwise complain that "Failed to execute goal on project jflex-maven-plugin: Could not resolve dependencies for project de.jflex:jflex-maven-plugin:maven-plugin"
3. Build sites with `cd jflex-maven-plugin ; mvn site`.
