<!--ts-->
   * [Uninstall from repository](Uninstallation.md#uninstall-from-repository)
   * [Uninstall manually from repository](Uninstallation.md#uninstall-manually-from-repository)
   * [Uninstall from system](Uninstallation.md#uninstall-from-system)

<!-- Added by: runner, at: Thu Oct 14 16:35:05 UTC 2021 -->

<!--te-->

## Uninstall from repository

`git-branchless` needs to be uninstalled on a per-repository basis. To uninstall, run the following:

```
$ cd path/to/repo
$ git branchless init --uninstall
```

## Uninstall manually from repository

If you don't want to run the above, you can uninstall from a repository by doing the following by hand:

* Check the files in `.git/hooks` and delete any which are managed by `git-branchless`.
* Check `.git/config` and remove any undesired aliases or settings.

## Uninstall from system

To remove `git-branchless` from your system altogether, uninstall it with Cargo:

```
$ cargo uninstall git-branchless
```

Note that this will break any repositories which still have `git-branchless` installed, as they will be unable to run their Git hooks.
