The grammar and built-in functions will almost certainly change!

The following functions are defined:

- `union(x, y)`: all commits that are in `x` or `y`.
- TODO

The following binary operations are defined:

- `+`, `|`, `or`: same as `union`.
- `&`, `and`: same as `intersection`.
- `-`: same as `difference`.
  - Note that `foo-bar` is parsed as a branch name. To force the binary operation parsing, write `foo - bar` instead.
- `%`: same as `only`.
- `:`: same as `range`.
- `..`: same as `range`.
  - This will probably change in the future to match Jujutsu's definition: "Ancestors of `y` that are not also ancestors of `x`, both inclusive. Equivalent to `:y ~ :x`. This is what `git log` calls `x..y` (i.e. the same as we call it)."