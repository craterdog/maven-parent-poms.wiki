### Root
The *root* project provides a root level `pom.xml` file that is inherited by all other parent `pom.xml` files that are provided by this git repository. This root `pom.xml` file defines dependencies on the following projects:
 * Plugins
   * `maven-source-plugin` (with attach source)
   * `maven-javadoc-plugin`
   * `maven-scm-plugin`
   * `maven-release-plugin` (`autoversionsubmodules`)
   * `maven-deploy-plugin`
   * `maven-gpg-plugin` (only when a passphrase is passed)

To use it to create a new parent `pom.xml` file, simply include the following block in your new parent `pom.xml` file:
```xml
    <parent>
        <groupId>com.craterdog.maven-parent-poms</groupId>
        <artifactId>root</artifactId>
        <version>x.y</version>
    </parent>
```

### Java Aggregator
The *java-aggregator* project provides a parent `pom.xml` file that can be inherited by Java multi-module projects that have an aggregator `pom.xml` file. This parent `pom.xml` file defines dependencies on the following projects:
 * Plugins
   * `maven-javadoc-plugin` (with aggregate set to true)

To use it as the parent POM for this type of project, simply include the following block in the `pom.xml` file for your Java aggregator project:
```xml
    <parent>
        <groupId>com.craterdog.maven-parent-poms</groupId>
        <artifactId>java-aggregator</artifactId>
        <version>x.y</version>
    </parent>
```

### Java API
The *java-api* project provides a parent `pom.xml` file that can be inherited by Java projects that define only interfaces and entities that contain no testable methods. This parent `pom.xml` file defines dependencies on the following projects:
 * Miscellaneous
   * `joda-time`
   * `oval`
 * Plugins
   * `maven-compiler-plugin` (java 1.8, show deprecation, Xlint args)
   * `maven-source-plugin` (attaches the sources)
   * `maven-javadoc-plugin` (includes links to the Java aPI)

To use it as the parent POM for this type of project, simply include the following block in the `pom.xml` file for your Java API project:
```xml
    <parent>
        <groupId>com.craterdog.maven-parent-poms</groupId>
        <artifactId>java-api</artifactId>
        <version>x.y</version>
    </parent>
```

### Java POJO
The *java-pojo* project provides a parent `pom.xml` file that can be inherited by Java projects that define only "plain old Java objects" or POJOs.  These projects typically contain simple Java classes that don't depend on any external frameworks. This parent `pom.xml` inherits the dependencies defined above for the java-api `pom.xml` file and also defines dependencies on the following additional projects:
 * Apache Commons
   * `commons-lang3`
   * `commons-io`
   * `commons-codec`
 * Logging
   * `slf4j-api`
   * `slf4j-simple`
   * `slf4j-ext`
   * `jcl-over-slf4j`
 * Unit Testing
   * `junit`
   * `easymock`
   * `mockito-all`

To use it as the parent POM for this type of project, simply include the following block in the `pom.xml` file for your Java POJO project:
```xml
    <parent>
        <groupId>com.craterdog.maven-parent-poms</groupId>
        <artifactId>java-pojo</artifactId>
        <version>x.y</version>
    </parent>
```
Note, the `pom.xml` file for the *java-pojo* project actually inherits from the `pom.xml` file for the *java-api* project and shares all of its definitions and dependencies.

### Java Component
The *java-component* project provides a parent `pom.xml` file that can be inherited by Java projects that utilize the Java Spring Framework.  These projects typically contain Java classes that will be used as beans within a Spring application. This parent `pom.xml` inherits the dependencies defined above for the java-pojo `pom.xml` file and also defines dependencies on the following additional projects:
 * Spring Framework
   * `spring-core` (`commons-logging` excluded)
   * `spring-expression`
   * `spring-beans`
   * `spring-aop`
   * `spring-context`
   * `spring-context-support`
   * `spring-test`
 * AOP
   * `cglib`
   * `aspectjtools`
   * `aspectjweaver`
 * JSON
   * `jackson-databind`
   * `jackson-datatype-joda`

To use it as the parent POM for this type of project, simply include the following block in the `pom.xml` file for your Java POJO project:
```xml
    <parent>
        <groupId>com.craterdog.maven-parent-poms</groupId>
        <artifactId>java-component</artifactId>
        <version>x.y</version>
    </parent>
```
Note, the `pom.xml` file for the *java-component* project actually inherits from the `pom.xml` file for the *java-pojo* project and shares all of its definitions and dependencies.

### Java Web Service
The *java-web-service* project provides a parent `pom.xml` file that can be inherited by Java projects that define only RESTful web service resources. This parent `pom.xml` inherits the dependencies defined above for the java-api and java-component `pom.xml` files and also defines dependencies on the following additional projects:
 * Spring Framework
   * `spring-web`
 * Apache CXF
   * `cxf-rt-frontend-jaxrs` (with multiple exclusions)
 * Jackson
   * `jackson-jaxrs-json-provider`
   * `jackson-jaxrs-xml-provider`
 * Plugins
   * `jetty-maven-plugin`

To use it as the parent POM for this type of project, simply include the following block in the `pom.xml` file for your Java web service project:
```xml
    <parent>
        <groupId>com.craterdog.maven-parent-poms</groupId>
        <artifactId>java-web-service</artifactId>
        <version>x.y</version>
    </parent>
```
Similarly, the `pom.xml` file for the *java-web-service* project actually inherits from the `pom.xml` file for the *java-component* project and shares all of its definitions and dependencies.
