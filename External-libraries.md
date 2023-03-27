CompaJ can load external libraries created with Java/Groovy and packaged as jar files.

# Desktop application

To load library simply put it into libraries folder which located in `${user.home}/CompaJ/lib`. All libraries will be loaded on CompaJ startup.

# REPL

To load libraries into REPL start it with `-l` flag and pass paths to all needed jar files.

Example: `-l /Users/danilarassohin/CompaJ/plugins/compj-plugin-example-1.0-SNAPSHOT.jar /Users/danilarassohin/CompaJ/plugins/aide.jar`

# Usage
To use classes from libraries just import them in your code.

