### Table of Contents
 * [Background](#background)
 * [Some Things to Think About Up Front](#some-things-to-think-about-up-front)
 * [Creating a Personal GitHub Account](#creating-a-personal-github-account)
 * [Creating a New GitHub Organization](#creating-a-new-github-organization)
 * [Creating a New GitHub Repository](#creating-a-new-github-repository)
 * [Creating a SonaType Account](#creating-a-sonatype-account)
 * [Generating a New Release](#generating-a-new-release)
 * [Publishing the JavaDocs](#publishing-the-javadocs)
 * [Tying it All Together](#tying-it-all-together)

### Background
Creating a new maven based open source project is not difficult, but there are some technical aspects that you must get correct or the [Maven Central Repository](https://maven.org) will reject the artifacts being published. This tutorial covers most of the steps needed to "jump start" your own open source maven project. Note, that this tutorial only focusses on the technical challenges of creating an open source project. A lot of its success depends on how well you "market" your project. For some excellent guidelines on that aspect see https://www.barryclark.co/starting-an-open-source-project/.

### Some Things to Think About Up Front
Each open source project should be fairly simple and self-contained. It should not contain a bunch of unrelated code that just got thrown together out of convenience. Think about which parts of your project may be useful to other projects and package them into separate open source projects. That way, other projects can simple include a maven dependency on the artifact(s) from your projects to take advantage of them. Each open source project will have its own git repository and license agreement. Make sure you know which [open source license agreement](https://en.wikipedia.org/wiki/Comparison_of_free_and_open-source_software_licenses) you want to use before you move on to the next step.

### Creating a Personal GitHub Account
Before you can do anything else you will need a _GitHub_ account. You can create one for free and host multiple _public_ git repositories using that account. For a small fee you can also use it to host private git repositories for projects that are not yet ready for primetime. The following steps walk you through creating your account:

1. Go to https://github.com.
1. Choose a username and password, and enter your email address, then click on the "Sign up for GitHub" button.
1. Select the type of plan you want (free, if you don't need private repositories) and click "Finish sign up".
1. You will need to upload your public ssh key to _GitHub_ so that it can be used to authenticate any git requests you make from your local system. This can be done by clicking on the "gear" shaped menu button in the upper right part of your home page and then clicking on "SSH keys" under the "Personal settings" box. For more details on ssh keys see this guide https://help.github.com/articles/generating-an-ssh-key.

There are some additional things you can do if you want better security. They are documented at the bottom of this article https://help.github.com/articles/signing-up-for-a-new-github-account.

### Creating a New GitHub Organization
Rather than tying your open source repositories to your personal account it is better to create a _GitHub Organization_ for your company (or the team of people that will be maintaining it). You will still be the default owner/administrator for the git repositories associated with the organization but then as personnel come and go, the organization provides a stable place to go to find the repositories. The following steps describe how to create a new organization:

1. Login to your GitHub account at https://github.com/${MyUserName}.
1. Click on the "+" menu item in the upper right corner of the home page and select "New organization".
1. Enter the name of the organization and an email address to be used to send any billing notices and receipts. Note, you might want to use an email alias for the organization rather than your personal email address.
1. Choose a cost plan for the new organization (free should be fine since the purpose of this organization is to publish open source software) and then click on the "Create organization" button.
1. You can then add additional owners and teams for this organization.

### Creating a New GitHub Repository
Once you have figured out what projects you want to publish, the following steps will help you create a new git repository for each one:

1. Go to your organization's GitHub site https://github.com/${MyOrganization}.
1. Create a new empty git repository within that organization by following the this "how-to" article https://help.github.com/articles/create-a-repo.
1. Clone the empty repository to your local file system:

    ```
    $ clone https://github.com/${MyUserName}/${MyProjectName}.git
    $ cd ${MyProjectName}
    ```

1. Copy your existing project code into the new local repository directory.
1. Add a README.md file to the root directory for your new project using the [GitHub Mark Down Language](https://help.github.com/categories/writing-on-github).
1. Commit the changes to the repository and push them out to _GitHub_:

    ```
    $ git add .  # add the README.md and all new project files to commit list
    $ git commit -m "Initial version of the project."
    $ git push origin master
    ```

### Creating a SonaType Account
To be able to publish your open source Java artifacts in the [Maven Central Repository](https://maven.org) you must first create a new account with [SonaType](https://central.sonatype.org), the organization that manages the repository. The detailed instructions on how to do this are listed [here](https://central.sonatype.org/pages/ossrh-guide.html), but the following high level steps are involved:

1. Request a new JIRA account by clicking on this link and filling in your information: https://issues.sonatype.org/secure/Signup!default.jspa
1. Create a ticket requesting a new project by clicking on the following link and entering your project information (note, you generally only need one SonaType project for your company, for example, "com.craterdog": https://issues.sonatype.org/secure/CreateIssue.jspa?issuetype=21&pid=10134
1. It will take a day or two to validate and setup your new project so be patient and wait for the confirmation email before attempting to use it.
1. While waiting for the project to be setup, you should make sure your open source maven `pom.xml` files conform to the [requirements](https://central.sonatype.org/pages/requirements.html) published by SonaType. If they do not, all attempts to publish artifacts to your central repository will fail. The parent POMs provided by [this](https://github.com/craterdog/maven-parent-poms) project fulfill those requirements so start with them.
1. One of the requirements from above is to sign all your artifacts before publishing them to the central repository. To generate and configure a new public/private key pair click [here](https://central.sonatype.org/pages/working-with-pgp-signatures.html).
1. You will need to configure security settings in your local `~/.m2/settings-security.xml` file (click [here](https://maven.apache.org/guides/mini/guide-encryption.html) for details):

    ```xml
    <settingsSecurity>
        <master>{the bracketed base64 encoded result of "mvn --encrypt-master-password"}</master>
    </settingsSecurity>
    ```

1. You will also need to configure some things in your local `~/.m2/settings.xml` file:

    ```xml
    <settings
            xmlns="https://maven.apache.org/SETTINGS/1.1.0"
            xmlns:xsi="https://www.w3.org/2001/XMLSchema-instance"
            xsi:schemaLocation="https://maven.apache.org/SETTINGS/1.1.0 https://maven.apache.org/xsd/settings-1.1.0.xsd">

        <servers>
            <server>
                <id>ossrh</id>
                <username>myJIRAaccount</username>
                <password>{the bracketed base64 encoded result of "mvn --encrypt-password"}</password>
            </server>
        </servers>

        <profiles>
            <profile>
                <!-- add "-P nexus" to the command line to activate this profile-->
                <id>nexus</id>
                <properties>
                    <gpg.executable>gpg</gpg.executable>
                </properties>
            </profile>
            <profile>
                <id>ossrh</id>
                <properties>
                    <repository-id>ossrh</repository-id>
                    <repository-url>
                        https://oss.sonatype.org
                    </repository-url>
                    <repository-snapshot-url>
                        ${repository-url}/content/repositories/snapshots
                    </repository-snapshot-url>
                    <repository-release-url>
                        ${repository-url}/service/local/staging/deploy/maven2
                    </repository-release-url>
                </properties>
            </profile>
        </profiles>

        <activeProfiles>
            <activeProfile>ossrh</activeProfile>
        </activeProfiles>

    </settings>
    ```

### Generating a New Release
Once your open source project has been tested you are ready to release a new version of its artifacts to the [Maven Central Repository](https://search.maven.org). The following steps describe how to perform a release:

1. First, verify that all your javadoc comments are complete and correct. If the javadocs for the project to be released will reference the javadocs of another related project that you or someone else maintains, you can configure your `pom.xml` file to know how to reference those external projects as in the following example `pom.xml` snippet:

    ```xml
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-javadoc-plugin</artifactId>
                <version>${maven-javadoc-plugin-version}</version>
                <configuration>
                    <links>
                        <link>https://craterdog.github.io/java-general-utilities/${java-general-utilities-version}/package-list</link>
                        <link>https://craterdog.github.io/java-core-interfaces/${java-core-interfaces-version}/package-list</link>
                    </links>
                </configuration>
            </plugin>
        </plugins>
    </build>
    ```

1. Make sure everything in the project is checked into your _GitHub_ repository and that your `pom.xml` files do not contain any `SNAPSHOT` dependencies on projects outside of your project.
1. Perform the actual release by executing the following commands:

    ```
    $ cd ${MyProjectName}
    $ mvn -B release:prepare -P nexus  # you will be prompted for the gpg master password so be ready to paste it in...
    $ mvn release:perform -P nexus
    ```

    The `-B` option tells maven to use the default values for the release version numbers rather than prompting for them. If you want to do a major release, you should omit that option. The `-P` option specifies that the _nexus_ profile defined in the [`root/pom.xml`](https://github.com/craterdog/maven-parent-poms/blob/master/root/pom.xml) file should be used which does additional things like generating the javadocs and signing the resulting artifacts.
1. Assuming the release was accepted by the central repository, the new released artifacts should be searchable at the following site after about 10 minutes: https://search.maven.org/

### Publishing the JavaDocs
Among the released artifacts for a Java project is a `jar` file containing the javadocs for the project. But it would be even more useful if we could publish those javadocs to the _GitHub_ site that hosts the source for the project. We can use [_GitHub Pages_](https://help.github.com/categories/github-pages-basics) to do this. The following steps show how:

1. Branch the git repository for your project:

    ```
    $ mkdir javadoc
    $ cd javadoc
    $ git clone git@github.com:craterdog/${repository}.git
    $ cd ${repository}
    $ git checkout --orphan gh-pages  # create an orphaned branch
    $ git rm -rf .  # remove everything in the project
    $ touch .nojekyll  # turn off jekyll to allow symbolic links
    $ git add .nojekyll
    $ git commit -m "Created initial version."
    $ git push origin gh-pages
    ```

    This step only needs to be done once per git repository. The same branch can then be used there after.
1. Create a directory for the new version of the javadocs:

    ```
    $ mkdir ${version}
    $ cd ${version}
    ```

1. Download and extract the latest version of the javadocs for this project:

    ```
    $ curl -o ${jarfile} https://repo1.maven.org/maven2/com/craterdog/${repository}/${aggregator}/${version}/${jarfile}
    $ jar xvf ${jarfile}
    $ rm -rf META* ${jarfile}
    $ cd ..
    ```

1. Create a link to the latest version and commit the changes:

    ```
    $ ln -s ./${version} latest
    $ git add ${version} latest
    $ git commit -m "Added ${repository} version ${version} of the javadocs."
    $ git push origin gh-pages
    ```

1. The new directory structure will look something like this example:

    ```
    java-core-interfaces/
    ├── 3.1
    │   ├── allclasses-frame.html
    │   ├── allclasses-noframe.html
    │   ├── constant-values.html
    │   ├── craterdog
    │   │   └── core
    │   │       ├── Composite.html
    │   │       ├── Sequential.html
    │   │       ├── class-use
    │   │       │   ├── Composite.html
    │   │       │   └── Sequential.html
    │   │       ├── package-frame.html
    │   │       ├── package-summary.html
    │   │       ├── package-tree.html
    │   │       └── package-use.html
    │   ├── deprecated-list.html
    │   ├── help-doc.html
    │   ├── index-all.html
    │   ├── index.html
    │   ├── overview-tree.html
    │   ├── package-list
    │   ├── script.js
    │   └── stylesheet.css
    └── latest -> ./3.1
    ```
    Notice that the latest link can be made to point to each new release while keeping earlier releases in tact.

1. Now, the javadocs for the latest release are available at your _GitHub_ site: https://${project}.github.io/${repository}/latest/index.html

    For example, https://craterdog.github.io/java-collection-framework/latest/index.html

### Tying It All Together
A good open source project is easy to understand. The key to its simplicity is how the documentation is organized. Each _GitHub_ project comes with its own wiki. The following tips can be used to tie together the whole project:

1. Start with the `README.md` file. It is displayed on the home page of the project. Keep it fairly short but use it as a jumping off point to the rest of the documentation including:
   * Java Docs
   * Project Wiki
   * Release Notes
   * Company Web Site

1. The wiki home page for your project can be created simply by clicking on the "Wiki" link on the right side of your project page. The "Home" page should provide a brief overview of the project and why it is useful. You can also add additional pages with more details about specific aspects of the project. For example, you might add a "Getting Started" page that covers or provides links to the following topics:
   * Maven Dependencies
   * Java Docs
   * Code Examples
   * FAQs
   * Release Notes
   * Contributing to the Project

1. It is also easy to create a custom _navigation_ side bar that is displayed on the right side of each wiki page by clicking on the "Add a custom side-bar" link. Click [here](https://github.com/craterdog/java-collection-framework/wiki/getting-started) for an example project.
