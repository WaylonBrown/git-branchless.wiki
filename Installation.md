<!--ts-->
   * [Prerequisites](#prerequisites)
   * [Installation](#installation)
   * [Next steps](#next-steps)
   * [Troubleshooting](#troubleshooting)

<!-- Added by: runner, at: Mon Aug  1 03:07:45 UTC 2022 -->

<!--te-->

## Prerequisites

* **Git**: See [Git compatibility](https://github.com/arxanas/git-branchless/wiki/Git-compatibility).
* **Rust**: Install from https://rustup.rs. You can check your current Rust version, if any, by running `rustup show`.

## Installation

**NOTE**: due to https://github.com/arxanas/git-branchless/issues/127, you must install with the `--locked` flag for `cargo`.

**Step 1 of 3**. Install `git-branchless` with Cargo:

```
$ cargo install --locked git-branchless
```

If you would prefer to install the latest development version, you can instead run `cargo install --locked --git https://github.com/arxanas/git-branchless`. For more information on using development versions of `git-branchless`, see [the Runbook](https://github.com/arxanas/git-branchless/wiki/Runbook#manual-testing).

**Step 2 of 3**. Each Git repository needs to be opted into `git-branchless`. To do so, go to the repository and then run `git branchless init`. The output should look similar to this:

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

**Step 3 of 3** (recommended, but not required): Add an alias from `git` to `git-branchless wrap` to your shell resource file. For example:

```
$ echo >> ~/.bashrc "alias git='git-branchless wrap --'"
```

This will improve the `git undo` experience considerably, as it will be able to group more logically-related events.

## Next steps

To learn more about using `git-branchless`, visit the [Tutorial](https://github.com/arxanas/git-branchless/wiki/Tutorial). Or feel free to [start a discussion](https://github.com/arxanas/git-branchless/discussions).

It would also be appreciated if you [filled out the user survey](https://github.com/arxanas/git-branchless/discussions/330)!

## Troubleshooting

Q: Running `git branchless init` produces this error message:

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

Q: Running `git branchless init` produces this error message:

```
$ git branchless init                                                                                                                                                                                                                                    
dyld[63457]: missing symbol called
error: git-branchless died of signal 6
```

A: You may be using an old version of `rustc` on an M1 Mac. If so, try upgrading your `rustc` version to at least 1.57. See [#254](https://github.com/arxanas/git-branchless/issues/254) for more details.