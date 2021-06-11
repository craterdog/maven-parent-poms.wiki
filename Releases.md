### Release 3.20 (June 2021)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~maven-parent-poms~3.20)

#### Summary of Changes
The following summarizes the changes in this release:
 * Updated the parent POMs to depend on the latest (stable) versions of everything.

### Release 3.17 (November 2015)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~maven-parent-poms~3.17)

#### Summary of Changes
The following summarizes the changes in this release:
 * Updated the parent POMs to depend on the latest versions of everything and added the `failsafe` plugin to the build configuration for `java-pojo` so that it supports integration tests.
 * Added a 'verify' profile that contains all plugins that should be used prior to releasing a project.
 * Configured the `findbugs-maven-plugin` for reporting.
 * Separated out jacoco limit values as properties.
 * Moved some plugins from the 'nexus' profile to the 'verify' profile.  Both should now be used when doing a nexus release.

### Release 3.12 (June 2015)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~maven-parent-poms~3.12)
 * [Issue Tracking](https://github.com/craterdog/maven-parent-poms/issues?q=milestone%3A%22June+2015%22)

#### Summary of Changes
The following summarizes the changes in this release:
 * Split java-pojo module into a separate java-component module.  The java-pojo module just covers simple POJOs and the new java-component module adds in spring framework dependencies.

### Release 3.11 (March 2015)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~maven-parent-poms~3.11)
 * [Issue Tracking](https://github.com/craterdog/maven-parent-poms/issues?q=milestone%3A%22March+2015%22)

#### Summary of Changes
The following summarizes the changes in this release:
 * Added missing dependencies in java-web-service and java-pojo `pom.xml` files.
 * Removed a hard dependency on the sonatype repository.
 * Added lots of comments to the parent pom.xml files.

### Release 3.9 (January 2015)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~maven-parent-poms~3.9)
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
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~maven-parent-poms~3.7)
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

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~maven-parent-poms~3.6)

#### Summary of Changes
This is the first stable release of the `maven-parent-poms` project. The earlier releases were used to "boot strap" this project.
