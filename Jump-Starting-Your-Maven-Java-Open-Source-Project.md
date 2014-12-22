Creating a new maven based open source project is not difficult, but there are some technical aspects that you must get correct or the [Maven Central Repository](http://maven.org) will reject the artifacts being published. This tutorial covers most of the steps needed to "jump start" your own open source maven project. Note, that this tutorial only focusses on the technical challenges of creating an open source project. A lot of its success depends on how well you "market" your project. For some excellent guidelines on that aspect see http://www.barryclark.co/starting-an-open-source-project/.

### Creating a Personal GitHub Account
Before you can do anything else you will need a _GitHub_ account. You can create one for free and host multiple _public_ git repositories using that account. For a small fee you can also use it to host private git repositories for projects that are not yet ready for primetime. The following steps walk you through creating your account:
 1. Go to https://github.com.
 1. Choose a username and password, and enter your email address, then click on the "Sign up for GitHub" button.
 1. Select the type of plan you want (free, if you don't need private repositories) and click "Finish sign up".
 1. You will need to upload your public ssh key to _GitHub_ so that it can be used to authenticate any git requests you make from your local system. This can be done by clicking on the "gear" shaped menu button in the upper right part of your home page and then clicking on "SSH keys" under the "Personal settings" box. For more details on ssh keys see this guide https://help.github.com/articles/generating-ssh-keys.

There are some additional things you can do if you want better security. They are documented at the bottom of this article https://help.github.com/articles/signing-up-for-a-new-github-account.

### Creating a New GitHub Organization
Rather than tying your open source repositories to your personal account it is better to create a _GitHub Organization_ for your company (or the team of people that will be maintaining it). You will still be the default owner/administrator for the git repositories associated with the organization but then as personnel come and go, the organization provides a stable place to go to find the repositories. The following steps describe how to create a new organization:
 1. Login to your GitHub account at https://github.com/${MyUserName}.
 1. Click on the "+" menu item in the upper right corner of the home page and select "New organization".
 1. Enter the name of the organization and an email address to be used to send any billing notices and receipts. Note, you might want to use an email alias for the organization rather than your personal email address.
 1. Choose a cost plan for the new organization (free should be fine since the purpose of this organization is to publish open source software) and then click on the "Create organization" button.
 1. You can then add additional owners and teams for this organization.

### Some Things to Think About Up Front
Each open source project should be fairly simple and self-contained. It should not contain a bunch of unrelated code that just got thrown together out of convenience. Think about which parts of your project may be useful to other projects and package them into separate open source projects. That way, other projects can simple include a maven dependency on the artifact(s) from your projects to take advantage of them. Each open source project will have its own git repository and license agreement. Make sure you know which [open source license agreement](http://en.wikipedia.org/wiki/Comparison_of_free_and_open-source_software_licenses) you want to use before you move on to the next step.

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
 1. Add a README.md file to the root directory for your new project using the [GitHub Mark Down Language](https://help.github.com/articles/github-flavored-markdown/).
 1. Commit the changes to the repository and push them out to _GitHub_:
```
$ git add .  # add the README.md and all new project files to commit list
$ git commit -m "Initial version of the project."
$ git push origin master
```

### Creating a SonaType Account
TBD

### Generating a New Release
TBD

### Tying It All Together
TBD
