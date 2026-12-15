# BlueStar CLI Wiki

BlueStar ships an **agent-native command-line interface** built directly into the same executable as the GUI (`BlueStar.exe` on Windows, `BlueStar` / AppImage on Linux). It calls the exact same services as the desktop app (instance manager, Steam catalog, download queue, ReFix manager, Import DLCs, shortcuts, and settings), so scripts and AI agents can manage your library without clicking through windows.

## Quick Start

```bash
BlueStar cli <group> <command> [options] [--json]
BlueStar cli                  # start the interactive REPL
BlueStar --cli ...            # alias for `cli`
```

### Windows PowerShell Note (`WinExe`)
Because `BlueStar.exe` is a Windows GUI-subsystem binary (`WinExe`), pipe stdout in PowerShell so the shell waits for the process to finish and captures `$LASTEXITCODE`:

```powershell
# Human-readable output
BlueStar.exe cli doctor | Out-String

# Parseable JSON output
$info = (BlueStar.exe cli doctor --json | Out-String) | ConvertFrom-Json
$info.data
```

### Linux / AppImage

```bash
./BlueStar-v1.8.1-linux-x64.AppImage cli doctor --json
```

## First Commands to Try

```bash
# Inspect environment, Steam detection, library counts, and BLU status
BlueStar cli doctor --json

# List all games in your BlueStar library
BlueStar cli instances list --json

# Search the Steam catalog
BlueStar cli catalog search "Downwell" --limit 5 --json

# Check ReFix suite version and updates
BlueStar cli refix check-update --json
```

## Documentation Pages

- **[Output, Exit Codes & Safety](CLI-Output-and-Safety)**: `--json` envelopes, exit codes (`0`–`3`), `--dry-run`, `--yes` confirmation guards, stdout isolation, and instance reference matching.
- **[Instances & Steam Catalog](CLI-Instances-and-Catalog)**: Searching the catalog, creating/importing/cloning/updating/launching/killing/deleting instances.
- **[Downloads & Depots](CLI-Downloads-and-Depots)**: Listing depots, selective `--depots` downloads, live `--progress` phase streaming, and queue management.
- **[Emulators, ReFix & Import DLCs](CLI-Emulators-ReFix-and-DLCs)**: Deploying/uninstalling ReFix, reading `ReFix.ini`, Import DLCs, Steam shortcuts with playtime tracking, engine detection, and prerequisites.
- **[Mods, BLU, Settings & REPL](CLI-Mods-BLU-and-Settings)**: BLU membership activation/verification, Thunderstore search & local mods, Workshop queries, settings writes, interactive REPL, and AI agent integration.
