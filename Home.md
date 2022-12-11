![Maven Parent POMs](https://github.com/craterdog/maven-parent-poms/blob/master/docs/images/DNA.jpg)

# THIS REPOSITORY HAS BEEN ARCHIVED AND IS NO LONGER SUPPORTED

### Maven Parent POMs
[Apache Maven](https://maven.apache.org/) is a popular dependency management system that makes it easier to build software projects. Maven defines a "project object model" file called `pom.xml` for each project. It defines the dependencies that that project has on other projects and plugins. One of the nice features of Maven is the ability to inherit dependencies from a parent `pom.xml` file.

This open source Maven multi-module project provides a starter set of parent `pom.xml` files for use in creating new, open source ready, Maven projects. Each one includes a typical set of dependencies related to a specific type of project. For a tutorial on how to use these parent `pom.xml` files to "jump start" your maven/java based open source project, click [here](https://github.com/craterdog/maven-parent-poms/wiki/Jump-Starting-an-Open-Source-Project).

### Project Consistency
By having similar type projects inherit from the same parent `pom.xml` file we can make sure that each project uses the same version of each of the modules on which it depends. If we want to change that version to a newer version, we can do it consciously by changing it in one place (the parent `pom.xml` file) and have all projects that depend on it be automatically updated. This approach keeps the project `pom.xml` files as simple as possible.

### Aggregation vs Inheritance
In the Maven world there seems to be some confusion between these concepts. The idea of a parent `pom.xml` file was added to allow project definitions and dependencies to be inherited from the parent. However, in _multi-module_ Maven projects, the parent `pom.xml` file for each of the sub-modules is expected to be the aggregator `pom.xml` file located in the root directory of the project. But that `pom.xml` file is there to aggregate the sub-modules. Having it attempt to do both makes it confusing, bloated, and cannot be reused in other multi-module projects. This is a design flaw with Maven. But there is an easy work-around that is documented [here](https://github.com/craterdog/maven-parent-poms/wiki/frequently-asked-questions#why-dont-the-pomxml-files-in-the-sub-projects-of-a-multi-module-maven-project-reference-the-aggregator-pomxml-as-their-parents).

To begin using the _Crater Dog Technologies™_ Maven Parent POMs project, follow the links displayed in the sidebar to the right.
