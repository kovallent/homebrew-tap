# Kovallent Homebrew tap

```bash
brew install kovallent/tap/kovallent
```

[Kovallent](https://github.com/kovallent/kovallent) enforces parameter contracts across Python data pipelines: required parameters such as `target_environment`, hardcoded credentials, and infrastructure pinned to one environment. It runs locally, with no account and no network call. The formula is `kovallent` and the command is `kov`.

The formula installs the prebuilt release binary for macOS (Apple silicon and Intel) and Linux (x86-64 and ARM64). It doesn't need a Rust toolchain.

```bash
brew upgrade kovallent      # after a new release
brew uninstall kovallent
```

`Formula/kovallent.rb` is written by Kovallent's release workflow after each release. Changes to the formula belong in [`packaging/homebrew/formula.sh`](https://github.com/kovallent/kovallent/blob/main/packaging/homebrew/formula.sh), not here.

## Renamed from kv-cli

Until 0.17.1 the formula was `kv-cli`. `formula_renames.json` maps `kv-cli` to `kovallent`, so `brew upgrade` moves an existing install to the new formula. The formula also links `kv-cli` to `kov` for now; run under that name, Kovallent prints a note on stderr. The release workflow writes `formula_renames.json` and removes `Formula/kv-cli.rb` with the first `kovallent` release.
