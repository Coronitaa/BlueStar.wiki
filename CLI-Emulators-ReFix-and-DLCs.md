# Emulators, ReFix & Import DLCs

## Emulator & ReFix Commands

| Command | Description |
|---|---|
| `emulator options <ref>` | List ranked emulator options for an instance (e.g. `refix_goldberg`, `refix_goldberg_offline`, `refix_valve`). |
| `emulator deploy <ref> --option <id> [--dry-run]` | Deploy or switch the emulator on an instance (preserves DLC configuration). |
| `emulator uninstall <ref> --yes [--dry-run]` | Uninstall the emulator and restore original Steam API files. |
| `refix show <ref>` | Show the instance's ReFix configuration parsed directly from `ReFix.ini`. |
| `refix check-update` | Show the installed ReFix version and whether a newer release is available. |
| `refix releases` | List available ReFix releases. |
| `refix update-outdated --yes [--dry-run]` | Update ReFix on every instance running an older suite version. |

### Examples

```bash
BlueStar cli emulator options "Plants vs. Zombies" --json
BlueStar cli emulator deploy "Plants vs. Zombies" --option refix_goldberg --json
BlueStar cli refix show "Plants vs. Zombies" --json
```

## Import DLCs Commands

> **Disclaimer:** Import DLCs is intended strictly for declaring DLCs that you legally own. BlueStar does not promote piracy, and BlueStar's developers are not responsible for misuse of this tool.

| Command | Description |
|---|---|
| `dlc list <ref>` | List DLCs recorded for an instance. |
| `dlc status <ref>` | Report whether Import DLCs is installed (detects SmokeAPI, CreamAPI, and ReFix.ini `BypassLicenseCheck = true`), plus the legal disclaimer. |
| `dlc install <ref> --yes [--dry-run]` | Configure Import DLCs via the ReFix 2.7.3+ `import_dlcs.ps1` suite (or native fallback). |
| `dlc uninstall <ref> --yes [--dry-run]` | Remove Import DLCs and restore original Steam API DLLs. |

## Shortcuts, Engine Detection & Prerequisites

| Command | Description |
|---|---|
| `shortcuts add <ref> [--steam] [--desktop] [--start-menu] [--dry-run]` | Create shortcuts (defaults to `--steam`). Steam shortcuts route through `BlueStar --launch <id> --via-steam-shortcut` so Steam tracks playtime on the shortcut while preserving existing AppIDs and artwork. |
| `engine detect <ref>` | Detect the game engine (Unity, Unreal, Source, Generic, etc.) and primary executable. |
| `prerequisites check [<ref>]` | Check system prerequisites (Steam, Visual C++, Vulkan/Proton on Linux). Pass `<ref>` to also check game-specific prerequisites on Windows. |
