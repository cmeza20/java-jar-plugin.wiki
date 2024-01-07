```java
JarPluginManager.Builder<InterfaceClass> objectBuilder = JarPluginManager.builder(InterfaceClass.class)
                .setLogLevel(LogLevel.INFO)
                .setEntryName("Plugin-Entry")
                .setDisabledPluginSuffix(".disabled.jar")
                .setLog(new ConsoleJarPluginLog(LogLevel.INFO));
```
* ###### Use ######
```java
JarPlugin<InterfaceClass> jarPlugin = objectBuilder.build();
```

| ATTRIBUTE| TYPE                           | DESCRIPTION |  REQUIRED | DEFAULT VALUE |
|-----------|--------------------------------|----------|----------|----------|
|  setLogLevel(...)    | [LogLevel.enum]((https://github.com/cmeza20/java-jar-plugin/wiki/LogLevel))  | Defines the log level | FALSE | loglevel.INFO |
| setEntryName(...)     | String  | Defines the attribute name that the Manifest of the jar file will have | FALSE | "Plugin-Entry" |
| setDisabledPluginSuffix(...)     | String  | Defines the suffix that the file will have to be omitted | FALSE | ".disabled.jar" |
| setLog(...)     | [JarPluginLog](https://github.com/cmeza20/java-jar-plugin/JarPluginLog) | defines an implementation of the JarPluginLog interface, if it is set the "setLogLevel" will not be taken into account | FALSE | ConsoleJarPluginLog(LogLevel) |