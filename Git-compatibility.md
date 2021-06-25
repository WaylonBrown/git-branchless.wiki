# Compatible Git versions

You can check your installed version of Git by running `git version`.

The following versions of Git have been tested with `git-branchless`. Most functionality works with any version of Git, but the `git undo` command in particular requires Git's experimental `reference-transaction` hook.

| Git version | Compatible? | Supports undo? | Notes |
| :---: | :---: | :---: | --- |
| 2.24 | ✅ | ❌ | |
| 2.25 | ✅ | ❌ | |
| 2.28 | ❌ |    | Bug related to `reference-transaction` support.<br />No intention to fix at this time; upgrade your Git version.<br />File an issue if you really need Git v2.28. |
| 2.29 | ✅ | ✅ | First version with `git undo` support. |
| 2.30 | ✅ | ✅ | |
| 2.31 | ✅ | ✅ | See [#7](https://github.com/arxanas/git-branchless/issues/7). |

# Upgrading your version of Git

Upgrading Git depends on your operating system. Below are instructions for a few popular operating systems.

## Windows (Git for Windows)

Manual Download: [Git for Windows](https://gitforwindows.org/)

Using [Chocolatey](https://chocolatey.org/) (as Admin!):
```
choco upgrade git
```

Using [WinGet](https://docs.microsoft.com/en-us/windows/package-manager/winget/):
```
winget upgrade git
```

## Windows (Windows Subsystem for Linux)

```
sudo add-apt-repository 'deb http://ppa.launchpad.net/git-core/ppa/ubuntu groovy main'
sudo apt update
sudo apt install git
```


## macOS (Homebrew)

```
brew install git  # If you don't have Git installed via Homebrew already.
brew upgrade git  # If you do.
```

## Linux (Debian derivatives, including Ubuntu)

```
sudo add-apt-repository ppa:git-core/ppa
sudo apt update
sudo apt install git
```
