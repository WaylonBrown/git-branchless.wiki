# Prerequisites

* **Git**: Make sure you have Git installed on your system, preferably v2.29 or above. You can run `git version` in a terminal to confirm. See more information at [Git compatibility](https://github.com/arxanas/git-bracnhless/wiki/Git-compatibility).
* **Rust**: Make sure you have Rust installed on your system. You can run `rustup info` in a terminal to confirm. If not present, you can install it from https://rustup.rs.

# Installation

**Step 1 of 2**. Install `git-branchless` with Cargo:

```
$ cargo install git-branchless
```

If you would prefer to install the latest development version, you can instead run `cargo install --git https://github.com/arxanas/git-branchless`.

**Step 2 of 2**. Each Git repository needs to be opted into `git-branchless`. To do so, go to the repository and then run `git branchless init`. The output should look similar to this:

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

# Next steps

To learn more about using `git-branchless`, visit the [Tutorial](https://github.com/arxanas/git-branchless/wiki/Tutorial). Or check the workflow guides in the sidebar to learn more about a specific operation.

# Troubleshooting

Q: Running `git branchless init` produces an error message:

```
$ git branchless init
git: 'branchless' is not a git command. See 'git --help'.
```

A: Ensure that `git-branchless` is on your `PATH`. Since it was installed with `cargo`, you should see an entry for `.cargo/bin` on your `PATH`. For example:

```
$ echo "$PATH"
/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Users/wkhan/.local/bin:/Users/wkhan/.cargo/bin
```

If it's not present, try re-installing Rust from https://rustup.rs.