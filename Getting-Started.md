# Using Maven
### Repository:
```xml
<repository>
    <id>iso2013-repo</id>
    <url>https://iso2013.github.io/repo/</url>
</repository>
```
### Dependency (API):
```xml
<dependency>
    <groupId>net.blitzcube.peapi</groupId>
    <artifactId>API</artifactId>
    <version>PUT VERSION HERE</version>
</dependency>
```

### Dependency (Plugin) - **for shading only:**
```xml
<dependency>
    <groupId>net.blitzcube.peapi</groupId>
    <artifactId>Plugin</artifactId>
    <version>PUT VERSION HERE</version>
</dependency>
```

# Using Gradle
### Dependency (API):
```scala
compile "net.blitzcube.peapi:API:PUT VERSION HERE"
```

### Dependency (Plugin) - **for shading only:**
```scala
compile "net.blitzcube.peapi:Plugin:PUT VERSION HERE"
```