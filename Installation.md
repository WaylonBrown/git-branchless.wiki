## Requirements

* Requires Python 3.6 or later.
  * macOS: `brew install python3`.
* Tested to work with Git 2.24 or later. However, full functionality requires Git 2.29 or later (in particular, `git undo`).
  * macOS: A reasonably recent version of Git should already be available on your machine. However, you can install a later version with `brew install git`.

## Installation

Currently, `git-branchless` is distributed from the source repository. You can install or upgrade it with

```
$ pip3 install git+https://github.com/arxanas/git-branchless
```

Each Git repository needs to be opted into `git-branchless`. To do so, go to the repository and then run `git branchless init`. The output should look like this:

```
$ cd my/git/repo
$ git branchless init
Installing hook: post-commit
Installing hook: post-rewrite
Installing hook: post-checkout
Installing alias (non-global): git smartlog
Installing alias (non-global): git sl
Installing alias (non-global): git hide
Installing alias (non-global): git unhide
Installing alias (non-global): git prev
Installing alias (non-global): git next
Installing alias (non-global): git restack
Installing alias (non-global): git undo
```

To confirm that it works, run `git sl`. It should produce output like this:

```
⋮
◆ b2c57ae3 9m (master) docs: add README.md
```

## Uninstallation

To remove, run

```
$ pip3 uninstall branchless
```