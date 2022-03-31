<!--ts-->
   * [Releasing](#releasing)
   * [Unit Testing](#testing)
      * [Running tests locally](#running-tests-locally)
      * [Updating tests](#updating-tests)
      * [Running tests in CI](#running-tests-in-ci)
      * [Debugging tests in CI](#debugging-tests-in-ci)
   * [Manual Testing](#manual-testing)
      * [Manually testing from the git repo](#manually-testing-from-the-git-repo)
   * [Profiling](#profiling)
      * [With tracing](#with-tracing)
      * [With cargo-flamegraph](#with-cargo-flamegraph)
   * [Supported Git versions](#supported-git-versions)

<!-- Added by: runner, at: Sun Mar 27 20:11:36 UTC 2022 -->

<!--te-->

## Releasing

To release a new version:

* Update the version string in `Cargo.toml`.
* Update `CHANGELOG.md` and add a new header for the about-to-be-released version. Make sure to keep an empty `[Unreleased]` section header at the top.
* Commit the above changes with a message like `docs: release version v1.2.3`.
* Tag the previous commit with the version number (`git tag v1.2.3`).
* Push the commit to Github.
* Run `cargo publish` to publish the code to `crates.io`.
* [Create a Github release](https://github.com/arxanas/git-branchless/releases/new) for the version tag. Leave the release title empty to automatically use the tag name as the release title. Copy and paste the changelog contents for this version into the release notes.

## Unit Testing

### Running tests locally

Run tests with `cargo test`. The tests depend on the version of Git you're using, so you need to provide a Git environment via the `TEST_GIT` and `TEST_GIT_EXEC_PATH` environment variables. For example:

```sh
$ TEST_GIT=$(which git) TEST_GIT_EXEC_PATH=$(git --exec-path) cargo test  # use globally-installed version
$ TEST_GIT=/path/to/build/dir/git TEST_GIT_EXEC_PATH=/path/to/build/dir cargo test  # use the `git` executable inside /path/to/build/dir
```

To set default values for these environment variables so that you don't have to specify them each time, you can create a `config.toml` file like this (see [the Cargo documentation](https://doc.rust-lang.org/cargo/reference/config.html#hierarchical-structure)):

```toml
[env]
TEST_GIT = "/usr/local/bin/git"
TEST_GIT_EXEC_PATH = "/usr/local/Cellar/git/2.32.0_1/libexec/git-core"
```

Run the linter with `cargo clippy -- -D warnings` (see https://github.com/rust-lang/rust-clippy for installation instructions).

Run the formatter with `cargo fmt`, or through your editor.

### Updating tests

The project uses [`cargo-insta`](https://crates.io/crates/cargo-insta) for snapshot testing. You can download the command-line utility with `cargo install cargo-insta` to make it easier to update test cases when the output changes:

- Use `cargo insta accept` to accept all differences in snapshots.
- Use `cargo insta review` to review differences interactively.
- Use `cargo insta reject` to reject all differences in snapshots.

### Running tests in CI

Tests will automatically run in Github Actions when you open a pull request against the repository. These include various versions of Git on Linux, as well as on Windows.

Some builds only run later, for performance reasons:

* The macOS build does not run on pull requests since it takes a while to provision a machine (see https://github.com/arxanas/git-branchless/pull/24#discussion_r657571213).
* The latest Git master build does not run on pull requests since the executable may not be cached.

### Debugging tests in CI

If you're encountering strange test failures that only appear in CI, try adding a [Debugging with tmate](https://github.com/marketplace/actions/debugging-with-tmate) step to a failing Github Actions `.yml` workflow file:

```
- name: Setup tmate session
  uses: mxschmitt/action-tmate@v3
```

## Manual Testing

### Manually testing from the git repo

In order to test a build right from the git repo, e.g. `master` or a pull request, you can either build and install the binary "globally", or you can just build the binary and then run it without installing it. (At least, that's what I've been doing as I've been hacking around.)

```
# clone; checkout what you want to test; 
# e.g. git clone https://github.com/arxanas/git-branchless.git && cd git-branchless & gh pr checkout 326
# then ...

# either install "globally" via ...
$ cargo install --path .
$ cd my-repo
$ git restack ... 

# or just build it and run it locally via ...
$ cargo build
$ cd my-repo
$ /path/to/git-branchless-repo/target/debug/git-branchless restack ...
```

I have been doing the former when I have a test feature I want to play with in real work, and the latter when I just want to test something one-off.

## Profiling

### With `tracing`

`git-branchless` uses the `tracing` library for profiling. Only functions which are annotated with `#[instrument]` and explicitly-created `span!`s are captured in the traces. [Learn more...](https://github.com/arxanas/git-branchless/wiki/Coding#span-traces)

You can produce a profile by running a `git-branchless` command by setting certain environment variables:

* `RUST_PROFILE=1` to produce a profile with an automatically-generated name.
* `RUST_PROFILE=foo.json` to produce a profile written to `foo.json-*` (see below).
* `RUST_PROFILE_INCLUDE_ARGS=1` to include argument values in the function call traces.

For example:

```
$ RUST_PROFILE=foo.json cargo run -C /path/to/repo smartlog
...
$ git status
HEAD detached at f08491d
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        foo.json-0
```

Since `git-branchless` sometimes invokes itself in a subprocess (via Git hook), the nesting level is tracked internally, and you may see files of the form `foo.json-0`, `foo.json-1`, etc.

The produced profiles can be imported into [chrome://tracing](chrome://tracing) (on Google Chrome) or https://ui.perfetto.dev/ (all browsers).

### With `cargo-flamegraph`

You can use [cargo flamegraph](https://github.com/flamegraph-rs/flamegraph) to produce flamegraphs using a system profiler (`perf` on Linux or `dtrace` elsewhere). This is a relatively polished and low-configuration setup. In particular, it can be useful if you want to examine performance using a sampling rather than tracing method:

* **Pro**: In principle, it should have less runtime overhead.
* **Pro**: You can check the performance of function calls which aren't annotated for `tracing`, such as calls into the `libgit2` (a C library).
* **Con**: Not all function calls will be tracked, as they're merely sampled.

Note for macOS users: System Integrity Protection may require that you run `cargo flamegraph` as `root`, i.e. with `sudo`. Otherwise, `dtrace` may fail to attach to the process.

## Supported Git versions

See the compatibility matrix at https://github.com/arxanas/git-branchless/wiki/Git-compatibility. For now, `git-branchless` is committed to supporting Git v2.24 and later, where reasonable.

Note that the `reference-transaction` hook is only supported from Git v2.29 and later. This means that some tests will have different behavior in older versions of Git. Many tests check to see if reference transactions are supported before proceeding, e.g.

```rust
if !git.supports_reference_transactions()? {
    return Ok(());
}
```
