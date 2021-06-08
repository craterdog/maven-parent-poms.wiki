### Maven Dependencies
To get started using these parent POM files, include something like the following dependency in your
maven `pom.xml` file:

```xml
    <parent>
        <groupId>com.craterdog.maven-parent-poms</groupId>
        <artifactId>java-pojo</artifactId> <!-- or whichever parent POM project is right for your project -->
        <version>x.y</version>
    </parent>
```

The parent `pom.xml` file artifacts for this project are available from the _Maven Central Repository_.

### Multi-Module Projects
Often a project will be structured as a multi-module maven project so that each subproject is maintained and released together. If the sub-projects are of different types they each require a different parent `pom.xml` file containing the dependencies that are appropriate for that type of project.  The parent `pom.xml` files provided by this _GitHub_ project can be used as the parent `pom.xml` files for sub-projects as well, with one important addition to the declaration. For example, if one of the sub-projects defines Java POJOs, the following should be used to define its parent POM:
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

### Writing Some Code
When you are ready to start writing code that depends on the _Crater Dog Technologies_™ Maven Parent POMs here are some additional resources that can help:
 * [Apache Maven - Introduction to the POM](https://maven.apache.org/guides/introduction/introduction-to-the-pom.html)
 * [POM Examples](https://github.com/craterdog/maven-parent-poms/wiki/pom-examples)
 * [FAQs](https://github.com/craterdog/maven-parent-poms/wiki/frequently-asked-questions)

### Contributing to the Project
We would love to have your help with this project if you have the time and interest. If you find a bug or have an idea of an enhancement you would like to see added to the project, you can quickly submit a _change request_ using the project issue tracker by clicking [here](https://github.com/craterdog/maven-parent-poms/issues).

If you are very enthusiastic and want to try adding and fixing code yourself, feel free to [fork the repository](https://help.github.com/articles/fork-a-repo/) by clicking on the "Fork" button in the upper right corner of the [project page](https://github.com/craterdog/maven-parent-poms). Once you have made your changes to the code you can initiate a [pull request](https://help.github.com/articles/using-pull-requests/) to get them integrated into the project.

To get more involved in this project, contact us at [craterdog@gmail.com](mailto:craterdog@gmail.com).
