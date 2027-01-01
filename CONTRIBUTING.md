# Contributing

Bug reports, fixes, documentation, and feature work from anyone are welcome. See
[AGENTS.md](AGENTS.md) for setup, commands, conventions and the quality gate.
The project is maintained by [Nilambar Sharma](https://nilambar.net/)
([@ernilambar](https://github.com/ernilambar)).

## Report a bug or propose a change

Open an issue at <https://github.com/ernilambar/zevterm/issues> with what you
expected, what happened, and the steps to reproduce.

## Open a pull request

- Branch off `main`, push your branch, and open a pull request against `main`.
- Write a clear, concise commit message and pull request description explaining
  what changed and why.
- Make sure the quality gate in [AGENTS.md](AGENTS.md) passes, and mention
  anything you could not verify locally.

## Release

Maintainers only. `version` in `main.go` is the single source of truth, and the
Release workflow rejects a tag that does not match it.

1. Bump `const version` in `main.go` and promote the unreleased changelog block
   in `CHANGELOG.md`.
2. Validate the changelog with
   `npx --yes @nilambar/flatlog@3.4.0 validate X.Y.Z` and run the quality gate
   from [AGENTS.md](AGENTS.md).
3. Commit, tag the version, and push the tag:

```sh
git tag v0.2.0
git push origin v0.2.0
```

The Release workflow builds `darwin/arm64`, packages the `.app` with
`cmd/buildapp`, and publishes `<Name>-macos-arm64.zip` and `SHA256SUMS` to a
GitHub Release with the notes from `flatlog get-release-notes`. Intel Macs and
universal binaries are not supported.

## Resources

- [go-gui documentation](https://github.com/go-gui-org/go-gui)
- [go-term](https://github.com/go-gui-org/go-term)
