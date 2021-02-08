With `git-branchless`, most concepts are the same as with regular Git. The main things to understand are...

* When commits are visible or hidden to you in the smartlog.
* What warnings Git will give you about abandoning commits, which you can ignore.

## Main branch

The "main branch" is the single branch into which all commits are eventually merged/rebased. This is typically named something like `master`, `main`, `mainline`, `trunk`, etc. The alternative is to have multiple long-lived branches, which might be periodically merged together.

The branchless workflow assumes that all of your work is based off of a single main branch. It's not able to render multiple long-lived branches well.

To configure the name of main branch, see [Configuration](https://github.com/arxanas/git-branchless/wiki/Configuration#branchlessmainbranch). By default, the name of the main branch is assumed to be `master`.

## Visibility

In Git, once a commit is not accessible via a branch, it's difficult to return to. For example, if you make a commit to `branch1`, then check out `branch2` and delete `branch1`, then you may need to look up on Stack Overflow how to get your commit back. (In practice, these commits are usually available through `git reflog`, but the interface is not ergonomic.)

In `git-branchless`, all commits you've recently worked on are visible in the smartlog (`git sl`), regardless of whether a branch points to those commits. In that sense, branches are no longer strictly necessary, other than the main branch: you can access all of your work without making any more branches.

When you make a commit, it's marked as visible. It's later marked as hidden when you do run `git hide` to explicitly hide it.

Certain commands can also automatically "rewrite" a commit. Since Git commits are immutable, this creates a new commit, rather than updating the existing one. Such an operation causes the original commit to become hidden and the new one to become visible. Normally, this behaves intuitively, and you don't need to worry about it.

Here are some examples of rewrite operations, which will automatically hide old versions of commits:

* `git commit --amend`: rewrites the current commit.
* `git rebase`: rewrites a sequence of commits, by moving it one place to another.
* `git rebase -i`: rewrites a sequence of commits interactively.

## Restacking

A set of commits based on top of one another is referred to as a "stack".

Sometimes, when you do a rewrite operation (such as `git commit --amend`), the current commit is updated, but descendant commits are not moved to be based off of the updated current commit.

In these cases, `git branchless` will warn you that the operation abandoned some number of commits or branches. You can run `git restack` to fix up your repo in such cases.

`git restack` is idempotent. It's safe to run multiple times. (A restack operation may require that you resolve merge conflicts. After you're done, you may have to run `git restack` again to continue the restack operation.)

## Detached HEAD mode

Sometimes, git will warn you that you've entered "detached HEAD" mode. [You can learn more here](https://www.git-tower.com/learn/git/faq/detached-head-when-checkout-commit/). Entering detached HEAD mode is unusual for normal Git workflows, but is quite common for the branchless workflow.

One way to enter detached HEAD mode is to checkout a commit directly by commit hash, instead of by branch name.

There's nothing to worry about in this case. If you want to exit detached HEAD mode, check out a branch.

## Orphaned commits

An "orphaned" or "abandoned" commit is a commit that is not accessible by a branch. When you're in detached HEAD mode, and you make a commit, Git may warn you that the commit you've just created is orphaned.

Just like detached HEAD mode, this is unusual for a regular Git workflow, but is no cause for concern in the branchless workflow. You can always see all commits that you're working on with `git sl`.

## Garbage collection

Ordinarily, Git garbage collects all orphaned commits and deletes them after a period of time, under the assumption that you're not using them anymore, and they're just taking up space.

In the branchless workflow, this behavior is suppressed. Orphaned commits are not allowed to be garbage collected by Git unless they are also hidden (see "Visibility"). That is to say, Git won't garbage collect commits as long as they're still visible in the smartlog, even if they don't have a branch attached to them.

To emphasize, git-branchless only ever causes *fewer* commits to be garbage-collected than normal.

The practical impact is that old hidden commits may be garbage-collected by Git after some time. 