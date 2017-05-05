This page is intend to help you setup the development environment and reveal the processes for contribution.

## Developing
### Prerequisite
* [Visual Studio 2017](https://www.visualstudio.com/downloads/) (Recommended)

### Build
Firstly, please check your .NET Core CLI version by running:

    dotnet --version

And the expected version is: 1.0.1

Then, restore the nuget packages when necessary under the root folder of the repository:

    dotnet restore

Build the product:

    dotnet build

### Test
We use [xUnit](https://xunit.github.io/) and [Moq](https://github.com/Moq/moq4/wiki/Quickstart) for our unit tests. To run unit tests:

    dotnet test tests\UnitTests\UnitTests.csproj


### Code-Conventions
We use C# and please follow the coding conventions here: [C# Coding Conventions](https://msdn.microsoft.com/en-us/library/ff926074.aspx). When there is special conventions, we will post it here.

### Branches
* The default branch is 'develop'. Please submit all pull requests for new features to this branch.
* For new features, create branch like feature/<feature-name>, for example:

    
        feature/better-readme

* For bug fixes, create branch like bug/<issue-number>, for exmaple, if the issue to track the bug is #100:
        
        bug/100

* Once the features are integrated and ready to release, it will be merged back to master. All releases will be shipped out of master branch. The specific commit will be tagged for releases.
