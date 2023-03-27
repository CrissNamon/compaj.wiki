CompaJ have plugins system which can extend standard functionality with new classes.

# Packaged plugins
Packaged plugins are jar files with compiled source code.

## Install in REPL
To load plugins into REPL start it with -l flag and pass paths to all plugin files:

```bash
java -jar repl.jar -l /plugins/compj-plugin-example-1.0-SNAPSHOT.jar
```

If plugin loaded successfully you will see such log message:

```bash
[INFO] CompaJ: Loading libs: [/plugins/compj-plugin-example-1.0-SNAPSHOT.jar]
```

Otherwise you will get error message:

```bash
java.lang.RuntimeException: Plugin not found: /plugins/compj-plugin-example-1.0-SNAPSHOT.jar
```

## Install in Desktop app
In desktop app plugins are loaded from special folder. It located in `${user.home}/CompaJ/libs/`. All jar files must be placed there. They will be loaded automatically on startup.

# Raw plugins
Raw plugins are raw source code files which will be compiled and loaded on CompaJ startup. This type of plugins is preferable, cause you can see source code and check it for danger code.

## Install
Installation of raw plugins in REPL and desktop app is equal. Just move plugin folder to `${user.home}/CompaJ/plugins/` directory
