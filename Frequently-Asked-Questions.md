### Why don't the `pom.xml` files in the sub-projects of a multi-module maven project reference the aggregator `pom.xml` as their parents?
That is how most example multi-module maven projects are shown on the Internet. However, if you think about it, that approach doesn't really make sense for most multi-module projects. The reason is that each sub-project implements a different part of the application architecture, for example:
 * user interface
 * RESTful web resources
 * service API
 * service implementation
 * data accessor object (DAO)

Each of these parts has very different maven dependencies.  Placing all of those dependencies in the same parent `pom.xml` file is confusing and cumbersome. It also doesn't allow those dependencies to be shared by other multi-module projects that have a similar structure. Placing the dependencies that are relevant to a specific type of sub-project in its own parent `pom.xml` file resolves this problem.