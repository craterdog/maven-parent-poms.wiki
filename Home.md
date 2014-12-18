![Maven Parent POMs](https://github.com/craterdog/maven-parent-poms/blob/master/docs/images/DNA.jpg)

### Maven Parent POMs
This maven multi-module project provides a starter set of parent pom.xml files for use in creating new, open source ready, maven projects. Each one includes a typical set of dependencies related to a specific type of project. For a tutorial on how to use these parent `pom.xml` files to "jump start" your maven/java based open source project, click [here](https://github.com/craterdog/maven-parent-poms/wiki/Jump-Starting-Your-Maven-Java-Open-Source-Project).

### Maven Dependencies
To get started using these parent POM files, include something like the following dependency in your
maven pom.xml file:

```xml
    <parent>
        <groupId>com.craterdog.maven-parent-poms</groupId>
        <artifactId>java-pojo</artifactId> <!-- or whichever parent POM project is right for your project -->
        <version>x.y</version>
    </parent>
```

Or, if your project is a subproject of a *multi-module* maven project, you will need to add an empty
 `<relativePath/>` attribute as follows:

```xml
    <parent>
        <groupId>com.craterdog.maven-parent-poms</groupId>
        <artifactId>java-pojo</artifactId> <!-- or whichever parent POM project is right for your project -->
        <version>x.y</version>
        <relativePath/>
    </parent>
```

See the [wiki](https://github.com/craterdog/maven-parent-poms/wiki/getting-started#using-parent-poms-in-multi-module-maven-projects)
for details on why this is necessary.

The parent pom.xml file artifacts for this project are available from the _Maven Central Repository_.

### Writing Some Code
When you are ready to start writing code that takes advantage of the _Crater Dog Technologies_™ Java Collection Framework here are some additional resources that can help:
 * [Java Docs](http://craterdog.github.io/java-collection-framework/latest/index.html)
 * [Code Examples](https://github.com/craterdog/java-collection-framework/wiki/code-examples)
 * [FAQs](https://github.com/craterdog/java-collection-framework/wiki/frequently-asked-questions)

### Contributing to the Project
We would love to have your help with this project if you have the time and interest. If you find a bug or have an idea of an enhancement you would like to see added to the project, you can quickly submit a _change request_ using the project issue tracker by clicking [here](https://github.com/craterdog/java-collection-framework/issues).

If you are very enthusiastic and want to try adding and fixing code yourself, feel free to [fork the repository](https://help.github.com/articles/fork-a-repo/) by clicking on the "Fork" button in the upper right corner of the [project page](https://github.com/craterdog/java-collection-framework). Once you have made your changes to the code you can initiate a [pull request](https://help.github.com/articles/using-pull-requests/) to get them integrated into the project.

To get more involved in this project, contact us at [craterdog@gmail.com](mailto:craterdog@gmail.com).