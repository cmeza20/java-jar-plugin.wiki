```java
JarPlugin<InterfaceClass> jarPlugin = JarPluginManager.builder(InterfaceClass.class).build();
```
* ###### InterfaceClass could be any interface ######
* ###### [JarPluginManager.builder definition](https://github.com/cmeza20/java-jar-plugin/wiki/JarPluginManager.Builder) ######

| METHOD NAME| RETURN TYPE                           | DESCRIPTION | 
|-----------|--------------------------------|----------|
|  [jarPlugin(File file)](https://github.com/cmeza20/java-jar-plugin/wiki/Load-Jar)    | Optional<InterfaceClass>  | Initializes a class of type InterfaceClass from the Jar file|
| [loadJarDirectory(File folder)](https://github.com/cmeza20/java-jar-plugin/wiki/Load-Jar-Directory)     | List<InterfaceClass>  | Initializes classes of type InterfaceClass from the directory|