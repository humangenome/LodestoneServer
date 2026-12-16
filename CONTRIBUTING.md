# Contributing to LodestoneServer

## Which repo do I file against?

| You are looking at | File it here |
|---|---|
| A running server: startup, world saving, ports, server query, configuration | [HumanGenome/LodestoneServer](https://github.com/HumanGenome/LodestoneServer/issues) |
| The Lodestone app: installing, connecting, the server list, updates | [HumanGenome/Lodestone](https://github.com/HumanGenome/Lodestone/issues) |
| Not sure | Either. It gets moved. |

## Reporting bugs

Open an issue using the **Bug report** template. Include:

- Lodestone version (the release tag, e.g. `v0.2.10`)
- Your Delverium build (Steam build ID if you know it)
- Host OS
- Steps to reproduce
- `BepInEx\LogOutput.log` and `lodestone\boot-report.txt` from the server's folder, with passwords and addresses removed
- Whether it reproduces on a clean world

If your issue is about a hosted server you rent (the control panel, billing or support), contact your host directly.

## Feature requests

Open an issue using the **Feature request** template. Describe what you are trying to run, not how you think it should be built.

## Security issues

Do not open a public issue. See [SECURITY.md](.github/SECURITY.md).

## Changelog

The release workflow publishes the `CHANGELOG.md` section for the tag being released, word for word, as the release page. So:

- Every release needs a `## [x.y.z] - YYYY-MM-DD` section before it can be tagged
- Components are `### Server` and `### Client`, and nothing else
- Change types are `#### Added`, `#### Changed`, `#### Fixed`, `#### Removed`, in that order, and only the ones that apply
- Plain bullets, one line each: a line break inside a bullet shows up on the release page. No bold lead-ins except a literal `**Breaking:**`, no emoji, no marketing language, no internal references

`tools/ci/lint-release-notes.sh` enforces all of it, and `.github/workflows/checks.yml` runs it on every push, so a bad section fails on the commit that wrote it, not on the tag that would have published it.

## Version numbers

The tag, the version stamped in the build, and the CHANGELOG heading must all agree. `tools/ci/assert-version.sh` checks this and runs in both workflows. Run it locally before tagging:

```bash
tools/ci/assert-version.sh --tag vX.Y.Z
```

## Pull requests

Documentation and typo fixes are welcome. This project does not accept code pull requests.

## Code of conduct

Be civil. Be technical. Do not post game-piracy or anti-cheat-evasion material in issues or pull requests.
