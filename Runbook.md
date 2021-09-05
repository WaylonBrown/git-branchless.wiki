# Running tests locally

Run tests with `cargo test`. The tests depend on the version of Git you're using, so you need to provide a Git executable as an environment variable with the `PATH_TO_GIT` variable. For example:

```
$ PATH_TO_GIT=$(which git) cargo test  # use globally-installed version
$ PATH_TO_GIT=/path/to/dir/git cargo test  # use the `git` executable inside /path/to/dir
```

Run the linter with `cargo clippy -- -D warnings` (see https://github.com/rust-lang/rust-clippy for installation instructions).

Run the formatter with `rustfmt`, or through your editor.

# Running tests in CI

Tests will automatically run in Github Actions when you open a pull request against the repository. These include various versions of Git on Linux, as well as on Windows.

Some builds only run later, for performance reasons:

* The macOS build does not run on pull requests since it takes a while to provision a machine (see https://github.com/arxanas/git-branchless/pull/24#discussion_r657571213).
* The latest Git master build does not run on pull requests since the executable may not be cached.

# Supported Git versions

See the compatibility matrix at https://github.com/arxanas/git-branchless/wiki/Git-compatibility. For now, `git-branchless` is committed to supporting Git v2.24 and later, where reasonable.

Note that the `reference-transaction` hook is only supported from Git v2.29 and later. This means that some tests will have different behavior in older versions of Git. Many tests check to see if reference transactions are supported before proceeding, e.g.

```rust
if !git.supports_reference_transactions()? {
    return Ok(());
}
```