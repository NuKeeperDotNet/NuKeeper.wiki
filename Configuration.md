![NuKeeper Logo](https://github.com/NuKeeperDotNet/NuKeeper/blob/master/assets/NuKeeperTopBar.jpg)

This page details all modes and configuration options in NuKeeper.

# Modes

## Inspect mode

Inspect mode is used to look at files already present on a file system and report possible updates, without any git or GitHub interaction, or changes made locally. A git token is not needed.

The `dir` option can be used to specify the folder to inspect, otherwise the current folder will be used.

```
$ dotnet run mode=inspect dir=c:\code\MyProject
```

## Update mode

Update mode is used to look at files already present on a file system and apply an update locally, without any git or GitHub interaction. A git token is not needed. Only one update is applied per run.

## Repository mode

In Repository Mode **NuKeeper** will perform version checks and generate pull requests for a single repository. From within the **NuKeeper** folder, point it at the https url of a GitHub repository, like this:

```
$ dotnet run mode=repository t=<GitToken> github_repository_uri=<RepoUrl>
```

## Organisation mode

In Organisation Mode **NuKeeper** will perform the checks and generate PRs for all repositories in the specified organisation that the provided `GitToken` has access to.

```
$ dotnet run mode=organisation t=<GitToken> github_organisation_name=<OrgName>
```

# Configuring NuKeeper

## Environment Variables

| Name                             | Required?                       | Overridable via CLI? |
|----------------------------------|---------------------------------|----------------------|
| NuKeeper_github_token            | Unless provided on command line | Yes (`t`)            |

 * *NuKeeper_github_token* You will need to [create a github personal access token](https://help.github.com/articles/creating-a-personal-access-token-for-the-command-line/) to authorise access to your github server in order to raise PRs. Be sure to check the "repo" scope when creating the token.

 If you have just created the environment variables, remember to restart your terminal and IDE before proceeding.

## Config Json

| Name                             | Required          | Overridable via CLI? | Default                             |
|----------------------------------|-------------------|----------------------|-------------------------------------|
| github_api_endpoint              | No                | Yes (`api`)          | https://api.github.com              |
| max_pull_requests_per_repository | No                | Yes (`maxpr`)        | 3                                   |
| max_repositories_changed         | No                | Yes (`maxrepo`)      | 10                                  |
| nuget_sources                    | No                | Yes (`sources`)      | https://api.nuget.org/v3/index.json |
| log_level                        | No                | Yes (`log`)          | Info                                |
| allowed_version_change           | No                | Yes (`change`)       | Major                               |
| fork_mode                        | No                | Yes (`fork`)         | PreferFork                          |
| report_mode                      | No                | Yes (`report`)       | Off                                 |
| min_package_age                  | No                | Yes (`age`)          | 7d                                  |
| github_labels                    | No                | Yes (`labels`)       | nukeeper                                  |

 * *github_api_endpoint* This is the api endpoint for the GitHub instance you're targeting. If you are using an internal GitHub server and not the public one, you must set it to the api url for your GitHub server. The value will be e.g. `https://github.mycompany.com/api/v3`. This applies to all modes.
 * *max_pull_requests_per_repository* The maximum number of pull requests to raise on any repository. Used in Repository and Organisation modes.
* *max_repositories_changed* The maximum number of repositories to change. Used in Organisation mode.
 * *nuget_sources* Semicolon-separated list of NuGet repositories to use when searching for updates and when installing them.
 * *log_level*. Controls how much output is displayed. Values are, from least output to most output: `Silent`, `Terse`, `Info`, `Verbose`.
 * *allowed_version_change* The greatest level of update that is allowed to packages, based on the version number difference. Values are:  `Major`, `Minor`, `Patch`.
 See [Semver](http://semver.org/) for what these mean.
 The default value `Major` will allow updates to the overall latest version even if it means accepting a new major version.

    For example, if you are currently using package `Foo` at version `1.2.3` and these new versions are available: `1.2.4` - a patch version change, `1.3.0` - a minor version change and `2.0.0` - a new major version.
    * If the allowed version change is `Major` (the default) you will get an update to the overall latest version, i.e. `2.0.0`.
    * If you set the allowed version change to `Minor`, you will get an update to `1.3.0` as now changes to the major version number are not allowed. Version `1.2.4` is also allowed, but the largest allowed update is applied.
    * If the allowed version change is `Patch` you will only get an update to version `1.2.4`.

 * *fork_mode* Values are `PreferFork`, `PreferSingleRepository` and `SingleRepositoryOnly`. Prefer to make branches on a fork of the target repository, or on that repository itself. See the section "Branches, forks and pull requests" below.
 * *report_mode* Values are `Off`, `On`, `ReportOnly`. This setting controls if a CSV report file of possible updates is generated. The default value `Off` means that no report is generated. `On` will generate it and then proceed with the run, `ReportOnly` is used to generate the report and then exit without making any PRs.

 *  *min_package_age* In order to not consume packages immediately after they are released, exclude updates that do not meet a minimum age.
The default is 7 days.
This age is the duration between the published date of the selected package update and now.
 A value can be expressed in command options as an integer and a unit suffix,
where the unit is one of `h` for hour, `d` for days, `w` for weeks. A zero with no unit is also allowed.
Examples: `0` = zero, `12h` = 12 hours, `3d` = 3 days, `2w` = two weeks.
 * *labels* Semicolon-separated list of labels to apply to GitHub pull requests.

## Command-line arguments

| Name                             | Required                   |
|----------------------------------|----------------------------|
| mode (m)                         | Yes                        |
| t                                | No                         |
| github_repository_uri (repo)     | Yes in Repository mode     |
| github_organisation_name (org)   | Yes in Organisation mode   |
| api                              | No                         |
| maxpr                            | No                         |
| maxrepo                          | No                         |
| log                              | No                         |
| include (i)                      | No                         |
| exclude (e)                      | No                         |
| sources                          | No                         |
| change                           | No                         |
| fork                             | No                         |
| report                           | No                         |
| age                              | No                         |
| dir                              | No                         |
| labels                           | No                         |

 * *mode* One of `repository`, `organisation`, `inspect`, `update` or synonyms `repo` and `org`.
 * *t* Overrides `NuKeeper_github_token` in environment variables.
 * *github_repository_uri* The repository to scan. Required in `repository` mode, not used `organisation` mode. Aliased to `repo`.
 * *github_organisation_name* the organisation to scan. Required in `organisation` mode, not used in `repository` mode. Aliased to `org`.
 * *api* Overrides `github_api_endpoint` in `config.json`. Must be a fully qualified URL.
 * *maxpr* Overrides `max_pull_requests_per_repository` in `config.json`.
 * *maxrepo* Overrides `max_repositories_changed` in `config.json`.
 * *log* Overrides `log_level` in `config.json`.
 * *include* Only consider packages matching this regex pattern.
 * *exclude* Do not consider packages matching this regex pattern.
 * *sources* Overrides `nuget_sources` in `config.json`.
 * *change* Overrides  `allowed_version_change` in `config.json`
 * *fork* Overrides  `fork_mode` in `config.json`
 * *report* Overrides `report_mode` in `config.json`
 * *age* Overrides `min_package_age` in `config.json`
 * *dir* Directory the folder to inspect in `inspect` mode. Not used in other modes.
 * *labels* Overrides `github_labels` in `config.json`.


# Branches, forks and pull requests

Nukeeper needs a repository that it can pull a copy of the code from, and a repository that it can push a new branch to. These might or might not be the same repository.

In the most general case, there are two repositories. The standard term for these is `upstream` and `origin`,
but [bear in mind that `origin` is forked off `upstream`. `origin` is the working copy, and the canonical original is `upstream`](https://stackoverflow.com/questions/9257533/what-is-the-difference-between-origin-and-upstream-on-github). In the NuKeeper code these are sometimes referred to as the "pull fork" and "push fork" respectively, since we pull from the first and push to the second.

### There are two possible workflows:

**Single-repository workflow**. The pull fork and push fork are the same repository. NuKeeper will pull from the repository, branch locally, make a change,  and push a change back to a branch on the same repository, then PR back to the `master` branch.

In this workflow, NuKeeper needs permission to push to the target repository.

**Fork workflow**. The pull fork and push fork are not the same repository. NuKeeper will pull from the upstream, branch locally, make a change, and push it back to a branch on the origin fork, then PR back to the `master` branch on the upstream.

This workflow can be used if:
-  the user (identified by the GitHub token) already has a repository with the right name, that is a fork of the target repository and we have permission to push there.
- Or the user does not have a repository with the right name, but it can be created as a fork of the target.

This is automatic, NuKeeper will find the fork, or attempt to create it if it does not exist.

The `ForkMode` option controls which workflows will be tried, and in what order. Values are `PreferFork`, `PreferSingleRepository` and `SingleRepositoryOnly`. The default is `PreferFork`.

In `PreferFork` mode, both workflows will be tried, with the Fork workflow tried first.
In `PreferSingleRepository` mode, both workflows will be tried, with the single-repository workflow tried first.
In the `SingleRepositoryOnly`, only the single-repository workflow will be tried.

If NuKeeper does not find a repository to push to, it will fail to process the upstream repository.

Public open-source projects on `github.com` that allow PRs from any outside user are very unlikely to allow that outsider to push to the project's repository, and so this case usually uses the fork workflow. Contributing to an open-source project starts with forking the repo to your own GitHub account.

Some organisations use the single-repository workflow, with all team members allowed to push to the shared repository. This is simpler in most ways.

<p align="center">
  <img src="https://github.com/NuKeeperDotNet/NuKeeper/blob/master/assets/Footer.svg" />
</p>