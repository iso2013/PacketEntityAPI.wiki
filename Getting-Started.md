# Using Maven
### Repository:
```xml
<repository>
    <id>iso2013-repo</id>
    <url>https://iso2013.github.com/repo/</url>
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
### Shading information (important):
**You must change the location of the net.blitzcube.peapi classes, but __not__ the net.blitzcube.peapi.api package!**

# Using Gradle
### Dependency (API):
```scala
compile "net.blitzcube.peapi:API:PUT VERSION HERE"
```

### Dependency (Plugin) - **for shading only:**
```scala
compile "net.blitzcube.peapi:Plugin:PUT VERSION HERE"
```