```java
JarPluginManager.Builder<InterfaceClass> objectBuilder = JarPluginManager.builder(InterfaceClass.class)               
                .setEntryName("Plugin-Entry")
                .setDisabledPluginSuffix(".disabled.jar");
```
* ###### Use ######
```java
JarPlugin<InterfaceClass> jarPlugin = objectBuilder.build();
```

| ATTRIBUTE| TYPE                           | DESCRIPTION |  REQUIRED | DEFAULT VALUE |
|-----------|--------------------------------|----------|----------|----------|
| setEntryName(...)     | String  | Defines the attribute name that the Manifest of the jar file will have | FALSE | "Plugin-Entry" |
| setDisabledPluginSuffix(...)     | String  | Defines the suffix that the file will have to be omitted | FALSE | ".disabled.jar" |
