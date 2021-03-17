# Installation

**Step 1**. Make sure Rust is installed on your system. You can install it from https://rustup.rs/.

`git-branchless` has been tested to work with Git 2.24 or later. However, full functionality requires Git 2.29 or later (in particular, for `git undo`).

**Step 2**. Install `git-branchless` with Cargo:

```
$ cargo install git-branchless
```

**Step 3**. Each Git repository needs to be opted into `git-branchless`. To do so, go to the repository and then run `git branchless init`. The output should look similar to this:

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

**Confirm installation**: `git-branchless` should now be set up for your repository. To confirm that it works, run `git sl`. It should produce output like this:

```
⋮
◆ b2c57ae3 9m (master) docs: add README.md
```

# Uninstallation

To remove, uninstall with Cargo:

```
$ cargo uninstall git-branchless
```