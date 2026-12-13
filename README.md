# MCP Pacemaker for Homebrew

> [!IMPORTANT]
> This tap is archived and stays on **2.0.2**. Use [girishkvs/homebrew-tap](https://github.com/girishkvs/homebrew-tap) instead. It has the same `mcp-pacemaker` formula and moves to each new npm release after testing on macOS and Linux:
>
> ```sh
> brew install girishkvs/tap/mcp-pacemaker
> ```
>
> If both taps are tapped, use the fully qualified name above. See [Existing Homebrew installations](#existing-homebrew-installations).

The product-specific Homebrew tap for [MCP Pacemaker](https://github.com/girishkvs/mcp-pacemaker), a local MCP process supervisor and transport bridge.

## Install

To install 2.0.2 from this tap, add the tap and trust this formula once:

```sh
brew tap girishkvs/mcp-pacemaker
brew trust --formula girishkvs/mcp-pacemaker/mcp-pacemaker
```

Then use the short product command:

```sh
brew install mcp-pacemaker
```

Or install with one fully qualified command:

```sh
brew install girishkvs/mcp-pacemaker/mcp-pacemaker
```

The one-command form adds the tap if needed and trusts only this formula. Homebrew 6 requires explicit trust for third-party formulas; `brew tap` alone does not grant it. See [Homebrew's tap trust documentation](https://docs.brew.sh/Tap-Trust).

## Existing Homebrew installations

To move an installation from this tap to [girishkvs/homebrew-tap](https://github.com/girishkvs/homebrew-tap):

```sh
brew uninstall girishkvs/mcp-pacemaker/mcp-pacemaker
brew untap girishkvs/mcp-pacemaker
brew tap girishkvs/tap
brew install girishkvs/tap/mcp-pacemaker
mcp-pacemaker --version
```

`brew untap` refuses while a formula from this tap is still installed, so uninstall first. The fully qualified install trusts only that formula. `brew uninstall` removes the package only; data under `~/.mcp-pacemaker` stays.

**If you ran `mcp-pacemaker init`,** Pacemaker runs from the installed 2.0.2 files, and 2.0.2 has no managed upgrade. Before the first command, read the 2.0.2 notes on [replacing a running installation](https://github.com/girishkvs/mcp-pacemaker/blob/a9fd5be23a50d4f3e3b787b678a8e85bdfb45fa2/README.md#replacing-or-rolling-back-a-running-installation): stop Pacemaker with `mcp-pacemaker stop` and make sure its auto-start can't restart it. After the last command, follow the same notes to re-register auto-start and confirm your host wiring. Don't run `mcp-pacemaker uninstall` for this move: it restores host-file backups, so later edits can be lost.

Until you untap this tap, both taps define a formula named `mcp-pacemaker`, so the short name is ambiguous. Use the fully qualified names above.

## Version and tested scope

This formula installs **2.0.2** from the checksum-pinned npm archive, with Homebrew `node@24` and the original dependency lock from source commit [`a9fd5be23a50d4f3e3b787b678a8e85bdfb45fa2`](https://github.com/girishkvs/mcp-pacemaker/tree/a9fd5be23a50d4f3e3b787b678a8e85bdfb45fa2). It uses `npm ci` and retains Homebrew's cooldown and script restrictions.

These exact formula bytes passed a canary on **macOS 15.7.9 ARM64, Homebrew 6.0.22**: syntax/style/audit, installation, all 48 locked production dependency versions, CLI help, `brew test`, an installed MCP round trip and unconfigured package removal.

Configured launchd setup/teardown, reboot/login, product upgrades, Node upgrades and Cellar cleanup are **not qualified**. Intel macOS and Linux are not qualified. The later process-leak and safe-upgrade fixes are **not included in 2.0.2**; no crash-safety guarantee across abrupt loss is claimed.

## Explicit setup

Package installation adds `mcp-pacemaker` and `mcp-bridge` only. It does not run setup or create a `brew services` job.

Back up your host configuration and review the [2.0.2 setup guide](https://github.com/girishkvs/mcp-pacemaker/blob/a9fd5be23a50d4f3e3b787b678a8e85bdfb45fa2/README.md) before opting in:

```sh
mcp-pacemaker init
```

Setup can change host MCP settings, import server definitions and register OS auto-start.

## Permanent removal

For an installation from this tap, review the [2.0.2 removal notes](https://github.com/girishkvs/mcp-pacemaker/blob/a9fd5be23a50d4f3e3b787b678a8e85bdfb45fa2/README.md#uninstall). If configured, run the installed CLI's teardown before removing the package:

```sh
mcp-pacemaker uninstall
brew uninstall girishkvs/mcp-pacemaker/mcp-pacemaker
```

An unconfigured installation only needs `brew uninstall`. This is permanent removal, not an upgrade or tap-switch procedure.

Product teardown affects managed bridges beyond one port and restores whole available host-file backups, so later edits can be lost. On macOS it unloads auto-start, but the launchd plist can remain. Files without backups and native Claude Code registrations remain unchanged. Data under `~/.mcp-pacemaker` is user data, not package payload.

## License

[MIT](LICENSE).
