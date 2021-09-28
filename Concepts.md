With `git-branchless`, most concepts are the same as with regular Git. The main thing to understand is when commits are visible or hidden to you in the smartlog.

## Main branch

The "main branch" is the single branch into which all commits are eventually merged/rebased. This is typically named something like `master`, `main`, `mainline`, `trunk`, etc. The alternative is to have multiple long-lived branches, which might be periodically merged together.

The branchless workflow assumes that all of your work is based off of a single main branch. It's not able to render multiple long-lived branches well.

To configure the name of main branch, see [Configuration](https://github.com/arxanas/git-branchless/wiki/Configuration#branchlessmainbranch). By default, the name of the main branch is assumed to be `master`.

## Commit stacks

Under a normal Git workflow, a series of related commits is usually referred to as a "branch". Since the branchless workflow doesn't necessarily involve branches, a series of related commits is instead called a "stack" of commits. (In some other workflows, it's also called a "patch stack" or "patch series".)

In the branchless workflow, a "stack" actually does not need to be a linear series of commits. We can use powerful workflows like [Divergent development](https://github.com/arxanas/git-branchless/wiki/Workflow:-divergent-development), in which a commit stack actually becomes a tree during the course of development, and is only flattened into a stack when it's ready to be reviewed or committed. We don't use terminology like "tree", "branch", or "fork" to describe this kind of development, since these terms are already in common use in Git.

## Restacking

Sometimes, when you do a rewrite operation (such as `git commit --amend`), the current commit is updated, but descendant commits are not moved to be based off of the updated current commit.

In these cases, `git-branchless` will warn you that the operation abandoned some number of commits or branches. You can run `git restack` to fix up your repo in such cases.

`git restack` is idempotent. It's safe to run multiple times. (A restack operation may require that you resolve merge conflicts. After you're done, you may have to run `git restack` again to continue the restack operation.)