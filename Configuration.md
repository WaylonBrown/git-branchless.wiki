<!--ts-->
   * [How to configure](Configuration.md#how-to-configure)
   * [Core](Configuration.md#core)
      * [branchless.core.mainBranch](Configuration.md#branchlesscoremainbranch)
   * [Smartlog](Configuration.md#smartlog)
      * [branchless.commitMetadata.branches](Configuration.md#branchlesscommitmetadatabranches)
      * [branchless.commitMetadata.differentialRevision](Configuration.md#branchlesscommitmetadatadifferentialrevision)
      * [branchless.commitMetadata.relativeTime](Configuration.md#branchlesscommitmetadatarelativetime)
   * [Restack](Configuration.md#restack)
      * [branchless.restack.preserveTimestamps](Configuration.md#branchlessrestackpreservetimestamps)
      * [branchless.restack.warnAbandoned](Configuration.md#branchlessrestackwarnabandoned)

<!-- Added by: runner, at: Thu Oct 14 16:34:44 UTC 2021 -->

<!--te-->

## How to configure

`git-branchless` is configured using `git config`.

_Example_: run `git config branchless.mainBranch foo` to set the main branch to `foo` for the current repository.

_Example_: run `git config --global branchless.mainBranch bar` to set the main branch to `bar` for all repositories on your machine. (You must still run `git branchless init` in each repository individually.)

## Core

### `branchless.core.mainBranch`

Type: string. Default: `master`.

Denotes the "main" branch for the repository. [Learn more...](https://github.com/arxanas/git-branchless/wiki/Concepts#main-branch)

_Note_: prior to `git-branchless` v0.3.2, this configuration option was called `branchless.mainBranch`.

_Example_: Github uses `main` as the main branch name for new repositories. To configure `git-branchless` to handle this, you can run

```
git config branchless.mainBranch main
```

_Example_: if you don't want to have a remote-tracking `master` branch in your repository at all, and base your work directly off of the remote repository's `master` branch, you can run

```
git config branchless.mainBranch origin/master
git branch -d master
```

## Smartlog

### `branchless.commitMetadata.branches`

Type: bool. Default: `true`.

In the smartlog, for each commit, render the list of local branches which point to it.

### `branchless.commitMetadata.differentialRevision`

Type: bool. Default: `true`.

In the smartlog, for each commit, if it appears to be linked to a Phabricator Differential revision, render it (such as `D12345`).

### `branchless.commitMetadata.relativeTime`

Type: bool. Default: `true`.

In the smartlog, for each commit, display approximately how long ago it was committed (such as `1d ago`).

## Restack

### `branchless.restack.preserveTimestamps`

Type: bool. Default: `false`.

Running `git restack` normally sets the "committed" timestamp for any restacked commits to the current time. Setting this to `true` causes `git restack` to instead set their committed timestamp to their original "authored" timestamp.

### `branchless.restack.warnAbandoned`

Type: bool. Default: `true`.

After rewrite operations (rebases, amends, cherry-picks, etc.), warn if a child commit was abandoned. A commit is considered abandoned if it is visible but its parent commit has been rewritten. It can then be fixed up with `git restack`.
