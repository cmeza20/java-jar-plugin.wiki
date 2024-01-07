```java
public interface JarPluginLog {
    void debug(String content);

    void debug(String content, Throwable e);

    void info(String content);

    void info(String content, Throwable e);

    void warn(String content);

    void warn(String content, Throwable e);

    void error(String content);

    void error(String content, Throwable e);

}
```

###### JarPluginLog Interface ######
