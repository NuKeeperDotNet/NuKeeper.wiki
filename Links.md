![NuKeeper Logo](https://github.com/NuKeeperDotNet/NuKeeper/blob/master/assets/NuKeeperTopBar.jpg)

### Other tools similar to NuKeeper

* The dotnet sdk commandline tools support package inspecttion. As of the end of 2018, you can run [`dotnet list package --outdated`](https://github.com/NuGet/Home/wiki/dotnet-list-package). 
* [Greenkeeper](https://greenkeeper.io/) is well-known for NPM package management in the node ecosystem. [npm-outdated](https://docs.npmjs.com/cli/outdated) is also used.
* [Dependabot](https://dependabot.com/) is a commercial service that supports many platforms, including .NET Core.
* [Renovate](https://renovatebot.com/) is another commercial multiplatform update automation tool that supports .NET Core.
* [dotnet-outdated](https://github.com/jerriep/dotnet-outdated) is a global tool to find outdated packages in .NET Core code. It can also perform updates.

### Using NuKeeper

[Using Azure DevOps Pipelines and NuKeeper to Automate NuGet Package updates](http://tattoocoder.com/using-azuredevops-pipelines-and-nukeeper-to-automate-nuget-package-updates/)

### People and blogs

Scott Hanselman has written on [NuKeeper](https://www.hanselman.com/blog/NuKeeperForAutomatedNuGetPackageReferenceUpdatesOnBuildServers.aspx), [DotNet Outdated](https://www.hanselman.com/blog/dotnetOutdatedHelpsYouKeepYourProjectsUpToDate.aspx) and [Dependabot](https://www.hanselman.com/blog/DependabotForNETCoreDependencyTrackingInGitHub.aspx).

Nate McMaster keeps [a big list of .NET Core global tools](https://github.com/natemcmaster/dotnet-tools) and  maintains [the CommandLineUtils library](https://github.com/natemcmaster/CommandLineUtils) that we use to parse the commandline in a manner similar to `dotnet` and other utilities.