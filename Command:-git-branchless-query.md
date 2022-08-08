<!--ts-->
   * [Description](#description)
   * [Usage](#usage)
   * [Querying branches](#querying-branches)

<!-- Added by: runner, at: Mon Aug  8 21:46:30 UTC 2022 -->

<!--te-->

## Description

*New in v0.3.13.*

`git branchless query` is used to execute queries about the commit graph. You can use the results interactively or as part of your scripts. Since `git branchless query` accepts [revsets](https://github.com/arxanas/git-branchless/wiki/Reference:-Revsets), you can issue more complicated queries than are possible with e.g. `git log`.

## Usage

`git branchless query` accepts a [revset expression](https://github.com/arxanas/git-branchless/wiki/Reference:-Revsets) and prints out a list of commit hashes corresponding to the commits that matched that expression. The output is topologically-sorted, i.e. ancestor commits will appear before descendant commits in the list.

## Querying branches

By default, `git branchless query` prints a list of commits. If you want to get the branches attached to those commits, you can add the `--show-branches` option. For example, to get the list of all branches pointing to draft commits, you could run:

```
$ git branchless query --show-branches 'draft() & branches()'
```