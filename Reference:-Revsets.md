The grammar and built-in functions will almost certainly change!

Names are resolved using the same logic as `git rev-parse`. Additionally, `.` is a synonym for `HEAD`.

The following functions are defined:

- `union(x, y)`: all commits that are in either `x` or `y`.
- `intersection(x, y)`: all commits that are in both `x` and `y`.
- `difference(x, y)`: all commits that are in `x` but not in `y`.
- `only(x, y)`: all commits which are ancestors of `x`, but not ancestors of `y`.
- `range(x, y)`: all commits which are both descendants of `x` and ancestors of `y`.
- `ancestors(x)`: all commits which are ancestors of commits in `x`.
  - A commit is an "ancestor" of `x` if it `x` or it is a parent of an ancestor of `x`. Note that this definition includes `x` itself in the set of ancestors of `x`.
- `descendants(x)`: all commits which are descendants of commits in `x`.
  - A commit is a "descendant" of `x` if it `x` or it is a child of a descendant of `x`. Note that this definition includes `x` itself in the set of descendants of `x`.
- `parents(x)`: all commits which are an immediate parent of a commit in `x`.
- `children(x)`: all commits which are an immediate child of a commit in `x`.
- `roots(x)`: all commits in `x` which have no immediate ancestors also in `x`.
- `heads(x)`: all commits in `x` which have no immediate descendants also in `x`.
- `draft()`: all [draft commits](https://github.com/arxanas/git-branchless/wiki/Command:-git-smartlog#public-commits).
- `stack()`: all draft commits in your current [commit stack](https://github.com/arxanas/git-branchless/wiki/Concepts#commit-stacks).

The following unary operations are defined:

- `::x`: same as `ancestors(x)`.
  - This will probably change to be just `:x` in the future.
- `x::`: same as `descendants(x)`.
  - This will probably change to be just `x:` in the future.

The following binary operations are defined:

- `+`, `|`, `or`: same as `union`.
- `&`, `and`: same as `intersection`.
- `-`: same as `difference`.
  - Note that `foo-bar` is parsed as a branch name. To force the binary operation parsing, write `foo - bar` instead.
- `%`: same as `only`.
- `:`: same as `range`.
- `..`: same as `range`.
  - This will probably change in the future to match Jujutsu's definition: "Ancestors of `y` that are not also ancestors of `x`, both inclusive. Equivalent to `:y ~ :x`. This is what `git log` calls `x..y` (i.e. the same as we call it)."