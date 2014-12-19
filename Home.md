![Maven Parent POMs](https://github.com/craterdog/maven-parent-poms/blob/master/docs/images/DNA.jpg)

### Maven Parent POMs
[Apache Maven](http://maven.apache.org/) is a popular dependency management system that makes it easier to build software projects. Maven defines a "project object model" file called `pom.xml` for each project. It defines the dependencies for that project on other projects and plugins. One of the nice features of Maven is the ability to inherit dependencies from a parent `pom.xml` file.

This maven multi-module project provides a starter set of parent pom.xml files for use in creating new, open source ready, maven projects. Each one includes a typical set of dependencies related to a specific type of project. For a tutorial on how to use these parent `pom.xml` files to "jump start" your maven/java based open source project, click [here](https://github.com/craterdog/maven-parent-poms/wiki/Jump-Starting-Your-Maven-Java-Open-Source-Project).

### Project Consistency
By having similar type projects inherit from the same parent `pom.xml` file we can make sure that each project uses the same version of the modules on which it depends. If we want to change that version to a newer version, we can do it consciously by changing it in one place (the parent `pom.xml` file). This approach keeps the `pom.xml` files as simple as possible.

### Aggregation vs Inheritance
TBD

To begin using the _Crater Dog Technologies™_ Maven Parent POMs project, follow the links displayed in the sidebar to the right.
