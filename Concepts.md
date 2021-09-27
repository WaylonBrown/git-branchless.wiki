With `git-branchless`, most concepts are the same as with regular Git. The main thing to understand is when commits are visible or hidden to you in the smartlog.

## Main branch

The "main branch" is the single branch into which all commits are eventually merged/rebased. This is typically named something like `master`, `main`, `mainline`, `trunk`, etc. The alternative is to have multiple long-lived branches, which might be periodically merged together.

The branchless workflow assumes that all of your work is based off of a single main branch. It's not able to render multiple long-lived branches well.

To configure the name of main branch, see [Configuration](https://github.com/arxanas/git-branchless/wiki/Configuration#branchlessmainbranch). By default, the name of the main branch is assumed to be `master`.

## Restacking

A set of commits based on top of one another is referred to as a "stack".

Sometimes, when you do a rewrite operation (such as `git commit --amend`), the current commit is updated, but descendant commits are not moved to be based off of the updated current commit.

In these cases, `git-branchless` will warn you that the operation abandoned some number of commits or branches. You can run `git restack` to fix up your repo in such cases.

`git restack` is idempotent. It's safe to run multiple times. (A restack operation may require that you resolve merge conflicts. After you're done, you may have to run `git restack` again to continue the restack operation.)

## Garbage collection

Ordinarily, Git garbage collects all orphaned commits and deletes them after a period of time, under the assumption that you're not using them anymore, and they're just taking up space.

In the branchless workflow, this behavior is suppressed. Orphaned commits are not allowed to be garbage collected by Git unless they are also hidden (see "Visibility"). That is to say, Git won't garbage collect commits as long as they're still visible in the smartlog, even if they don't have a branch attached to them.

To emphasize, `git-branchless` only ever causes *fewer* commits to be garbage-collected than normal.

The practical impact is that old hidden commits may be garbage-collected by Git after some time. You won't be able to access them, even with `git undo`.