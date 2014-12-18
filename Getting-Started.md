### Multi-Module Maven Projects
Often a project will be structured as a multi-module maven project so that each subproject is maintained and released together. If the sub-projects are of different types they each require a different parent pom.xml file containing the dependencies that are appropriate for that type of project.  The parent pom.xml files provided by this _GitHub_ project can be used as the parent pom.xml files for sub-projects as well, with one important addition to the declaration. For example, if one of the sub-projects defines Java POJOs, the following should be used to define its parent POM:

```xml
    <parent>
        <groupId>com.craterdog.maven-parent-poms</groupId>
        <artifactId>java-pojo</artifactId>
        <version>x.y</version>
        <relativePath/>
    </parent>
```

The empty `<relativePath/>` attribute tells maven that the parent POM is not the _aggregator_ POM from the multi-module project but, instead, should be searched for in the central maven repository. Without this attribute in the declaration, maven will generate a warning similar to the following:
```
    [INFO] Scanning for projects...
    [WARNING] 
    [WARNING] Some problems were encountered while building the effective model for com.craterdog.example:example-beans:jar:1.0-SNAPSHOT
    [WARNING] 'parent.relativePath' points at com.craterdog.example:aggregator instead of com.craterdog.maven-parent-poms:java-pojo, please verify your project structure @ line 25, column 13
    [WARNING] 
    [WARNING] It is highly recommended to fix these problems because they threaten the stability of your build.
    [WARNING] 
    [WARNING] For this reason, future Maven versions might no longer support building such malformed projects.
    [WARNING] 
```
The `<relativePath/>` attribute is only required in the parent pom declarations for sub-projects of multi-module projects.