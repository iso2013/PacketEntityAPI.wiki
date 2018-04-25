# Using Maven
### Repository:
```xml
<repository>
    <id>peapi-mvn-repo</id>
    <url>https://raw.github.com/iso2013/PacketEntityAPI/mvn-repo/</url>
    <snapshots>
        <enabled>true</enabled>
        <updatePolicy>always</updatePolicy>
    </snapshots>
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