# PowerTerminal

A block-based terminal for macOS with a command editor and an optional AI assistant. This repository holds the installers only.

## Download

Get the latest version from [Releases](https://github.com/rickgat/powerterminal-releases/releases/latest):

| Your Mac | File |
|---|---|
| Apple Silicon (M1 or later) | `PowerTerminal-0.1.0-Apple-Silicon.dmg` |
| Intel | `PowerTerminal-0.1.0-Intel.dmg` |

Not sure which one? Open the Apple menu > About This Mac. "Chip: Apple M…" means Apple Silicon.

## Install

1. Open the `.dmg` and drag PowerTerminal to Applications.
2. Open PowerTerminal. macOS blocks it the first time, because this early version is not notarized by Apple. Close that message.
3. Open System Settings > Privacy & Security, scroll down to the message about PowerTerminal and click **Open Anyway**. You only need to do this once.

Only do this for a copy you downloaded from this page. To check your download, compare the output of `shasum -a 256 <file>` with `SHA256SUMS.txt` in the release.

## Good to know

- This is an early version (0.1.0), tested on macOS 27. The Intel build was only tried through Rosetta, not on an Intel Mac.
- Everything except the assistant works offline and without an account.
- The assistant can use Apple Intelligence (macOS 26 or later), a local model such as Ollama, or your own API key.
- Your settings and history stay in `~/.powerterminal`. To uninstall, delete the app and that folder.

## Feedback

Found a problem? [Open an issue](https://github.com/rickgat/powerterminal-releases/issues) with your macOS version and what you did.
