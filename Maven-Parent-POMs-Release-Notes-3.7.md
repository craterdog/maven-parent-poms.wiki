The following dependency was added to the java-pojo pom.xml file to support marshaling and unmarshaling of Joda time related objects as JSON:
```xml
    <dependency>
        <groupId>com.fasterxml.jackson.datatype</groupId>
        <artifactId>jackson-datatype-joda</artifactId>
        <version>${jackson-version}</version>
    </dependency>
```