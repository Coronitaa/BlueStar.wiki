# Mods, BLU, Settings & REPL

## BLU Membership Commands

| Command | Description |
|---|---|
| `blu status` | Show current membership state (`None`, `Active`, `Expired`, `WrongDevice`, `Invalid`, `ClockWrong`) and expiry date. |
| `blu activate` | Activate BLU using a code from stdin or the `BLUESTAR_BLU_CODE` environment variable (never passed as an argument). |
| `blu verify` | Verify the local licence against the server without consuming another device slot. |

```bash
echo "YOUR-BLU-CODE" | BlueStar cli blu activate --json
```

## Mods & Steam Workshop

Mods commands require an active BLU membership (matching the GUI; otherwise they exit with code `1` and `blu_required`).

| Command | Description |
|---|---|
| `mods list <ref>` | List installed mods for an instance. |
| `mods install <ref> <file> [--dry-run]` | Install a local mod archive/file. |
| `mods uninstall <ref> <modId> --yes [--dry-run]` | Remove an installed mod. |
| `mods toggle <ref> <modId> --on\|--off` | Enable or disable a mod. |
| `mods search <ref\|community> [query...] [--limit <n>]` | Search Thunderstore packages by instance reference or community ID. |
| `mods communities [--search <text>] [--limit <n>]` | List Thunderstore communities. |
| `workshop info <publishedFileId>` | Fetch Steam Workshop item details. |
| `workshop support <appId>` | Check whether an AppID supports Steam Workshop. |

## Settings, Meta & Updates

| Command | Description |
|---|---|
| `help` | Print the built-in command reference. |
| `version` | Print BlueStar version and CLI schema version. |
| `doctor` | Environment summary (OS, architecture, AppData path, Steam path, instance counts, BLU state). |
| `settings show` | Print current settings with all API keys redacted. |
| `settings set <key> <value>` | Update a whitelisted setting: `language`, `download-dir`, `delete-depots-after-install`, `show-nsfw`, `show-drm`, `explore-grid-view`. Booleans accept `true/on/yes/1` and `false/off/no/0`. |
| `updates check` | Check GitHub for a newer BlueStar release. |

## Interactive REPL

Running `BlueStar cli` with no arguments opens an interactive session:

```text
BlueStar cli
> json on
> instances list
> refix check-update
> quit
```

REPL commands: any CLI command (without the `cli` prefix), plus `help`, `json on`, `json off`, `exit`, and `quit`. Quoted arguments work like a standard shell.

## AI Agent Integration

BlueStar includes a ready-to-use agent skill definition in the repository at [`skills/cli-anything-bluestar/SKILL.md`](https://github.com/Coronitaa/BlueStar/blob/main/skills/cli-anything-bluestar/SKILL.md) built following the CLI-Anything harness specification.
