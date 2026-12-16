# Changelog

Changes to this baseline, newest first. Each version is a tag (`vX.Y.Z`). TeamHardened pins one of them; its own [CHANGELOG 🡽](https://codefloe.com/TeamHardened/TeamHardened/src/branch/master/CHANGELOG.md) says when it moves to a newer one and what that changes on its hosts.

## v1.0.1 (2026-12-16)

- Setup: fork this repository and name your fork in both `projects` entries, each with its honeypot's `compose_file` (`cowrie/…`, `opencanary/…`), since TeamHardened hosts clone the repository rather than one directory of it.
- Fixed: Cowrie could fail every session ("exec request failed") when its retention sidecar started first and filled their shared volume with busybox's `/var`, leaving Cowrie without `lib/cowrie/tty`. The sidecar now starts after Cowrie and mounts the volume at `/cowrie-var`.

## v1.0.0 (2026-12-16)

- First version as a repository of its own, with its history from TeamHardened's `samples/honeypot/` (and `docs/honeypot/` before it, where it lived there). The files are those of TeamHardened at that date; links into TeamHardened are now absolute.
