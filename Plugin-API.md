Plugin API development is in progress.
See status on [Trello board](https://trello.com/c/3fHcygk0/8-feature-2)

Plugin API provides a way for developers to extend CompaJ system with new features.

# Install

## Build system
You can add Plugin API as a dependency in your maven, gradle, e.t.c project:

```xml
<dependency>
  <artifactId>plugin-api</artifactId>
  <groupId>tech.hiddenproject.compaj</groupId>
  // Use provided scope to exclude plugin-api from packaged jar
  // It will be provided by CompaJ at runtime
  <scope>provided</scope>
  <version>0.0.3</version>
</dependency>
```
## Manual
To use Plugin API without build system just download latest release jar at releases page and include it in your project.

# Provider class

## Creation
Your plugin can contain provider class which will be created during loading process.
Such class must meet the following requirements:
- have constructor with no arguments
- implement `tech.hiddenproject.compaj.plugin.api.CompaJPlugin` interface

CompaJ creates instances of all provider classes, so you can run any actions in constructor.

### Example
```java
public class MyPlugin implements CompaJPlugin {

  private static final Logger LOGGER = LoggerFactory.getLogger(MyPlugin.class);
  
  public MyPlugin() {
    LOGGER.info("Plugin started: {}", this.getClass());
  }
  
}
```

## Export
Providers can export other classes or themselves to CompaJ. It means that such classes will be auto imported in CompaJ environment and will be available for users by their names without explicit imports.

### Exports
To export other classes use `@Exports(Class[])`. Assume we have some `MyClass`:
```java
public class MyClass {

  public static double pI() {
    return Math.PI;
  }

}
```
To export this class into CompaJ:
```java
@Exports(MyClass.class)
public class MyPlugin implements CompaJPlugin {

  private static final Logger LOGGER = LoggerFactory.getLogger(MyPlugin.class);

  public MyPlugin() {
    LOGGER.info("Plugin started: {}", this.getClass());
  }

}
```

Now `MyClass` will be available in CompaJ:
```bash
> myClass = :MyClass
tech.hiddenproject.plugin.example.MyClass@56de6d6b
> MyClass.pI()
3.141592653589793
```

### ExportsSelf
Providers can export themselves with `@ExportSelf`:
```java
@ExportsSelf
public class MyPlugin implements CompaJPlugin {

  private static final Logger LOGGER = LoggerFactory.getLogger(MyPlugin.class);

  public MyPlugin() {
    LOGGER.info("Plugin started: {}", this.getClass());
  }
  
  public static int myFunc() {
    return 5;
  }

}
```

Now `MyPlugin` will be available in CompaJ:
```bash
> MyPlugin.myFunc()
5
```

# Make your plugin visible to CompaJ
CompaJ uses standard `ServiceLoader` from JDK. So to make your plugin visible you need to:
1) Create resource folder if it doesn't exists
2) Create META-INF folder
3) Create services folder inside META-INF
4) Create file with name `tech.hiddenproject.compaj.plugin.api.CompaJPlugin` and no extension
5) Place all canonical (package + class name) provider (classes implement CompaJPlugin) class names on each new line

Result structure should look like:

```
├── resources
│   ├── META-INF
│   │   ├── tech.hiddenproject.compaj.plugin.api.CompaJPlugin
│
```

File content should look like this:
```text
tech.hiddenproject.plugin.example.MyPlugin
tech.hiddenproject.plugin.example.AnotherPlugin
```

# Interact with other plugins
To interact with other plugins and main CompaJ components you can use `EventPublisher`. All communication is based on Pub-Sub pattern where components can send events with payloads to some topics and subscribe on that events.

# GROOVY-3010 bug
According to https://issues.apache.org/jira/browse/GROOVY-3010, Groovy ignores private modifier on class fields. In future it will be fixed with https://github.com/stansonhealth/ast-framework, but for now you can youse inner private classes to encapsulate fields.
