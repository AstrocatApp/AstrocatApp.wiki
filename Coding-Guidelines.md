# Coding Guidelines

## License Template
Each source file (.cpp/.h) must have the license text at the top. The license template is in the `src/resources` folder. It is best to set up your IDE to include this by default for every file. Every IDE is different, so check if your IDE supports it. For QT, it is in "Preferences -> C++ -> File Naming -> License Template". Unfortunately it is IDE wide, and not specific to a project, so don't forget to remove it when you are working on other projects.

## Coding Style
I am using the QT Default C++ coding style. Please try to follow the same coding style across the project. Nothing special. Spaces over Tabs.

## Merge Requests
* Do not commit directly into the AstrocatApp repository.
* First create a fork of the repository to your private space.
* Do your development in your own repository.
* GPG sign your commits. I will not enforce this yet, but probably will in the near future.
* When you are ready to merge, create a Merge Request.
* Give extra information in the comments section. Put as much detail as possible.
* If you are joining as a new contributor, please contact ozero@astrocat.app first.
