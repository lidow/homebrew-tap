# homebrew-tap

Homebrew formulae for projects published under this account.

```sh
brew install lidow/tap/aisomnia
```

| Formula | Project | What it is |
|---|---|---|
| `aisomnia` | [lidow/aisomnia](https://github.com/lidow/aisomnia) | Keep your Mac awake for the work, locked for compliance, asleep when the lid closes |

## Tap trust

Homebrew 6.0 and later load formulae from taps outside Homebrew only after you trust them ([Tap Trust](https://docs.brew.sh/Tap-Trust)).

- `brew install lidow/tap/aisomnia` (the full name) trusts exactly that formula. This is the recommended way.
- To install by short name, trust the formula first:

  ```sh
  brew tap lidow/tap
  brew trust --formula lidow/tap/aisomnia
  brew install aisomnia
  ```

- `brew trust lidow/tap` trusts every current and future formula in this tap. Prefer trusting single formulae.

If Homebrew warns that it is ignoring formulae from `lidow/tap` because tap trust is required, run `brew trust --formula lidow/tap/aisomnia`.

Formulae under `Formula/` are written by each project's release workflow (GoReleaser) on every tagged release. Do not edit them by hand; open an issue in the project instead.
