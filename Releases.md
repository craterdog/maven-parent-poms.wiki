### Release 3.12 (June 2015)

#### Quick Links
 * [Artifacts](http://search.maven.org/#artifactdetails%7Ccom.craterdog%7Cmaven-parent-poms%7C3.12%7Cpom)
 * [Issue Tracking](https://github.com/craterdog/maven-parent-poms/issues?q=milestone%3A%22June+2015%22)

#### Summary of Changes
The following summarizes the changes in this release:
 * Split java-pojo module into a separate java-component module.  The java-pojo module just covers simple POJOs and the new java-component module adds in spring framework dependencies.

### Release 3.11 (March 2015)

#### Quick Links
 * [Artifacts](http://search.maven.org/#artifactdetails%7Ccom.craterdog%7Cmaven-parent-poms%7C3.11%7Cpom)
 * [Issue Tracking](https://github.com/craterdog/maven-parent-poms/issues?q=milestone%3A%22March+2015%22)

#### Summary of Changes
The following summarizes the changes in this release:
 * Added missing dependencies in java-web-service and java-pojo `pom.xml` files.
 * Removed a hard dependency on the sonatype repository.
 * Added lots of comments to the parent pom.xml files.

### Release 3.9 (January 2015)

#### Quick Links
 * [Artifacts](http://search.maven.org/#artifactdetails%7Ccom.craterdog%7Cmaven-parent-poms%7C3.9%7Cpom)
 * [Issue Tracking](https://github.com/craterdog/maven-parent-poms/issues?q=milestone%3A%22January+2015%22)

#### Summary of Changes
The following summarizes the changes in this release:
 * A new `java-aggregator` parent POM submodule was added. This parent `pom.xml` file should be used as the parent for the aggregator `pom.xml` file for all Java multi-module maven projects. 
 * The _QOS SLF4J_ binding was removed from the `java-api` parent POM since the application should decide which binding to use.
 * The dependencies in all `pom.xml` files were updated to the latest versions.
 * Added the following `compilerArgs` to the `java-pojo/pom.xml` file to turn off unreliable annotation warnings:
   * `-Xlint:-processing`
   * `-proc:none`
 * Added a `<detectJavaApiLink>true</detectJavaApiLink>` property to the maven-javadoc-plugin declaration in the java-api `pom.xml` file.

### Release 3.7 (November 2014)

#### Quick Links
 * [Artifacts](http://search.maven.org/#artifactdetails%7Ccom.craterdog%7Cmaven-parent-poms%7C3.7%7Cpom)
 * [Issue Tracking](https://github.com/craterdog/maven-parent-poms/issues?q=milestone%3A%22November+2014%22)

#### Summary of Changes
The following summarizes the changes in this release:
 * The following dependency was added to the `java-pojo` `pom.xml` file to support marshaling and unmarshaling of Joda time related objects as JSON:

    ```xml
        <dependency>
            <groupId>com.fasterxml.jackson.datatype</groupId>
            <artifactId>jackson-datatype-joda</artifactId>
            <version>${jackson-version}</version>
        </dependency>
    ```

### Release 3.6 (October 2014)
This is the first stable release of the `maven-parent-poms` project. The earlier releases were used to "boot strap" this project.