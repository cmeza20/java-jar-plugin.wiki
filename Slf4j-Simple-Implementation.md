### This project includes the implementation of "slf4j-simple"

```xml
<dependency>
  <groupId>org.slf4j</groupId>
  <artifactId>slf4j-simple</artifactId>
  <version>${slfj4.version}</version>
</dependency>
```

##### _If you want to change or omit this implementation for another one simply exclude it in your pom.xml_

```xml
<dependency>
    <groupId>com.cmeza</groupId>
    <artifactId>java-jar-plugin</artifactId>
    <version>${latest-version}</version>
    <exclusions>
        <exclusion>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-simple</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```