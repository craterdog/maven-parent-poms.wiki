### Release 3.7 (November 2014)
The following dependency was added to the `java-pojo` `pom.xml` file to support marshaling and unmarshaling of Joda time related objects as JSON:
```xml
    <dependency>
        <groupId>com.fasterxml.jackson.datatype</groupId>
        <artifactId>jackson-datatype-joda</artifactId>
        <version>${jackson-version}</version>
    </dependency>
```

### Release 3.6 (October 2014)
This is the first stable release of the `maven-parent-poms` project. The earlier releases were used to "boot strap" this project.