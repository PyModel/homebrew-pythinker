# homebrew-pythinker

> [!WARNING]
> This tap is retired and no longer receives updates. Pythinker Code now ships from
> [PyModel/homebrew-tap](https://github.com/PyModel/homebrew-tap).

Former Homebrew tap for [Pythinker Code](https://github.com/PyModel/pythinker-code).
The formulae here are frozen at the versions they held when the tap was retired.

## Move `pythinker-code` to the new tap

Homebrew refuses to untap while a formula from the tap is installed, so uninstall first:

```sh
brew uninstall pythinker-code
brew untap pymodel/pythinker
brew install pymodel/tap/pythinker-code
```

## `pythinker-ai`

`pythinker-ai` is frozen here at 2.7.1 and has no formula in the new tap. Keep this tap
only if you still install it through Homebrew. The package is also published on PyPI as
[`pythinker-ai`](https://pypi.org/project/pythinker-ai/).
