### Project Aggregator POM
The following example shows a simple `pom.xml` file for a multi-module Java project that aggregates the sub-modules so that they can be built and released as a unit. It inherits all of its dependencies and declarations from the _Crater Dog Technologies_™ `root` parent POM file:
```xml
<project
        xmlns="https://maven.apache.org/POM/4.0.0"
        xmlns:xsi="https://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="https://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <organization>
        <name>XYZ Corp</name>
        <url>https://xyzcorp.com</url>
    </organization>

    <parent>
        <groupId>com.craterdog.maven-parent-poms</groupId>
        <artifactId>java-aggregator</artifactId>
        <version>3.12</version>
    </parent>

    <groupId>com.xyzcorp.my-cool-web-service</groupId>
    <artifactId>my-cool-service-aggregator</artifactId>
    <packaging>pom</packaging>
    <version>2.5-SNAPSHOT</version>
    <name>XYZ Cool Service Aggregator</name>
    <description>This project aggregates the sub-modules for a cool service.</description>

    <contributors>
        <contributor>
            <name>Jane Developer</name>
            <email>jdev@xyzcorp.com</email>
            <organization>XYZ Corp</organization>
        </contributor>
    </contributors>

    <modules>
        <module>my-cool-service-api</module>
        <module>my-cool-service-implementation</module>
        <module>my-cool-service-resources</module>
    </modules>

    <scm>
        <connection>scm:git:git@github.com:xyzcorp/cool-service.git</connection>
        <tag>HEAD</tag>
    </scm>

</project>
```
Notice that the only thing this file does is define the aggregated sub-modules. It is _not_ used by the sub-modules to inherit dependencies.

### Service API POM
The following example shows a simple `pom.xml` file for a Java API project that inherits all of its dependencies from the _Crater Dog Technologies_™ `java-api` parent POM file:
```xml
<project
        xmlns="https://maven.apache.org/POM/4.0.0"
        xmlns:xsi="https://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="https://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <organization>
        <name>XYZ Corp</name>
        <url>https://xyzcorp.com</url>
    </organization>

    <parent>
        <groupId>com.craterdog.maven-parent-poms</groupId>
        <artifactId>java-api</artifactId>
        <version>3.12</version>
        <relativePath />
    </parent>

    <groupId>com.xyzcorp.my-cool-web-service</groupId>
    <artifactId>my-cool-service-api</artifactId>
    <packaging>jar</packaging>
    <version>2.5-SNAPSHOT</version>
    <name>XYZ Cool Service API</name>
    <description>This project defines the domain entity classes and service interface for a cool service.</description>

    <contributors>
        <contributor>
            <name>Jane Developer</name>
            <email>jdev@xyzcorp.com</email>
            <organization>XYZ Corp</organization>
        </contributor>
    </contributors>

    <scm>
        <connection>scm:git:git@github.com:xyzcorp/cool-service.git</connection>
        <tag>HEAD</tag>
    </scm>

</project>
```
Notice how simple this file is since it inherits all of its dependencies from the parent POM file.

### Service Implementation POM
The following example shows a simple `pom.xml` file for a Java service implementation project that inherits dependencies from the _Crater Dog Technologies_™ `java-pojo` parent POM file and adds in some of its own dependencies:
```xml
<project
        xmlns="https://maven.apache.org/POM/4.0.0"
        xmlns:xsi="https://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="https://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <organization>
        <name>XYZ Corp</name>
        <url>https://xyzcorp.com</url>
    </organization>

    <parent>
        <groupId>com.craterdog.maven-parent-poms</groupId>
        <artifactId>java-component</artifactId>
        <version>3.12</version>
        <relativePath />
    </parent>

    <groupId>com.xyzcorp.my-cool-web-service</groupId>
    <artifactId>my-cool-service-implementation</artifactId>
    <packaging>jar</packaging>
    <version>2.5-SNAPSHOT</version>
    <name>XYZ Cool Service Implementation</name>
    <description>This project defines the implementation for a cool service.</description>

    <contributors>
        <contributor>
            <name>Jane Developer</name>
            <email>jdev@xyzcorp.com</email>
            <organization>XYZ Corp</organization>
        </contributor>
    </contributors>

    <properties>
        <java-general-utilities-version>3.5</java-general-utilities-version>
        <java-primitive-types-version>3.3</java-primitive-types-version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>com.xyzcorp.my-cool-web-service</groupId>
            <artifactId>my-cool-service-api</artifactId>
            <version>2.5-SNAPSHOT</version>
        </dependency>
        <dependency>
            <groupId>com.craterdog</groupId>
            <artifactId>java-general-utilities</artifactId>
            <version>${java-general-utilities-version}</version>
        </dependency>
        <dependency>
            <groupId>com.craterdog</groupId>
            <artifactId>java-primitive-types</artifactId>
            <version>${java-primitive-types-version}</version>
        </dependency>
    </dependencies>

    <scm>
        <connection>scm:git:git@github.com:xyzcorp/cool-service.git</connection>
        <tag>HEAD</tag>
    </scm>

</project>
```
Notice that this file only adds in the dependencies that are needed by this sub-module and not already inherited from its parent POM file.

### Web Resources POM
The final example shows a simple `pom.xml` file for the web service resources project that is used to expose the service defined above to the web as resources. It inherits dependencies from the _Crater Dog Technologies_™ `java-web-service` parent POM file and adds in some of its own dependencies:
```xml
<project
        xmlns="https://maven.apache.org/POM/4.0.0"
        xmlns:xsi="https://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="https://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <organization>
        <name>XYZ Corp</name>
        <url>https://xyzcorp.com</url>
    </organization>

    <parent>
        <groupId>com.craterdog.maven-parent-poms</groupId>
        <artifactId>java-web-service</artifactId>
        <version>3.12</version>
        <relativePath />
    </parent>

    <groupId>com.xyzcorp.my-cool-web-service</groupId>
    <artifactId>my-cool-service-resources</artifactId>
    <packaging>jar</packaging>
    <version>2.5-SNAPSHOT</version>
    <name>XYZ Cool Service Resources</name>
    <description>This project defines the web resources for a cool service.</description>

    <contributors>
        <contributor>
            <name>Jane Developer</name>
            <email>jdev@xyzcorp.com</email>
            <organization>XYZ Corp</organization>
        </contributor>
    </contributors>

    <properties>
        <webservice-context>/CoolService/v2</webservice-context>
        <java-primitive-types-version>3.3</java-primitive-types-version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>com.xyzcorp.my-cool-web-service</groupId>
            <artifactId>my-cool-service-api</artifactId>
            <version>2.5-SNAPSHOT</version>
        </dependency>
        <dependency>
            <groupId>com.craterdog</groupId>
            <artifactId>java-primitive-types</artifactId>
            <version>${java-primitive-types-version}</version>
        </dependency>
    </dependencies>

    <scm>
        <connection>scm:git:git@github.com:xyzcorp/cool-service.git</connection>
        <tag>HEAD</tag>
    </scm>

</project>
```
Notice that by using spring injection (which is enabled by the modules inherited from the parent POM file, we can define the resources such that they do not depend directly on the service implementation, but instead only on the service API.
