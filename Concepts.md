With `git-branchless`, most concepts are the same as with regular Git. The main concept to understand is when commits are visible or hidden to you in the smartlog (or other operations).

## Main branch

To configure the main branch, [see the documentation](https://github.com/arxanas/git-branchless/wiki/Configuration#branchlessmainbranch).

TODO: explain more about the main branch.

## Visibility

In Git, once a commit is not accessible via a branch, it's difficult to return to. For example, if you make a commit to `branch1`, then check out `branch2` and delete `branch1`, then you may need to look up on Stack Overflow how to get your commit back. (In practice, these commits are usually available through `git reflog`, but the interface is not ergonomic.)

In `git-branchless`, all commits you've recently worked on are visible in the smartlog (`git sl`), regardless of whether a branch points to those commits. In that sense, branches are no longer strictly necessary (other than the main branch): you can access all of your work without making them. On the other hand, commits made by others aren't visible by default in the smartlog, under the assumption that they're not relevant to your current work.

TODO: explain more about what causes commits to be hidden/visible.

## Garbage collection

TODO: explain about the impact of garbage collection.