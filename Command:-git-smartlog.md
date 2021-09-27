* [Description](#description)
* [Usage](#usage)
* [Public commits](#public-commits)
* [Which commits are visible?](#which-commits-are-visible)

# Description

The *smartlog* is a graphical representation of your commit graph. Unlike `git log --graph`, it's focused around commits you've made, rather than all of the commits in your repository.

The smartlog is primarily useful for people who work with many commits or branches as part of their development workflow, especially if they frequently edit those commits (such as with `git commit --amend` or `git rebase -i`).

# Usage

Use `git smartlog` (aliased to `git sl` by default) to render the smartlog. If you didn't have any branches other than `master`, it would look something like this:

```
$ git sl
⋮
◆ 86bdeac0 47d (master) Revert "Update foo"
```

Once you make some commits, they should show up in the smartlog:

```
$ git sl
⋮
◇ 86bdeac0 47d (master) Revert "Update foo"
┃
● 8d4738cd 1d new message
```

Notice that your currently checked-out commit has a filled-in icon.

# Public commits

`git-branchless` expects your repository to have a main branch. The commit which the main branch points to and its ancestors are considered "public" commits. Commits which you've been working on locally are considered "draft" commits. (This terminology [comes from Mercurial](https://www.mercurial-scm.org/wiki/Phases)).

The smartlog aims to show all of your draft commits and only the latest public commit. The following icons are used in the smartlog.

* Public commits are marked with a diamond icon: `◇`.
  * The mnemonic is that published history shouldn't be rewritten, and instead should be considered immutable. A diamond is hard and unyielding, which also evokes immutability.
* Draft commits are marked with a circle icon: `◯`.
* Under some circumstances, you may see a hidden commit, marked with an x icon: `✕`.
  * Ordinarily, hidden commits are not visible in the smartlog. Its presence in the smartlog usually means that you should fix it somehow, such as by rebasing its descendant commits.

# Which commits are visible?

A commit is visible in the smartlog if one of the following conditions applies:

* A branch or reference is pointing to it.
  * This includes the reference `HEAD`. The commit which you have checked out will always appear in the smartlog.
* You committed it, and it hasn't been rewritten or manually hidden.
  * Since Git commits are immutable, such an operation involves hiding the old commit and showing the new one.
  * `git commit --amend` is an example of a rewrite operation.
* It has a visible descendant commit other than the main branch commit.
* It's a public commit and has been rewritten or manually hidden.

You usually don't need to worry about these rules explicitly.