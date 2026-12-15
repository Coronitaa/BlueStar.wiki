# Instances & Steam Catalog

## Steam Catalog Commands

| Command | Description |
|---|---|
| `catalog search <query...> [--limit <n>]` | Search the Steam store (`--limit` between `1` and `50`, default `10`). `search <query...>` works as a shortcut. |
| `catalog suggest <term...>` | Title suggestions for a partial search term. |
| `catalog metadata <appId>` | Full Steam store metadata for an AppID (developer, publisher, genres, platforms, Metacritic, description). |
| `catalog dlc <appId>` | List DLCs registered on Steam for an AppID. |
| `catalog events` | Current Steam store events and sales. |
| `catalog tags [--group <key>]` | Steam tag catalog, optionally filtered to one group. |

### Examples

```bash
BlueStar cli catalog search "Downwell" --limit 3 --json
BlueStar cli catalog metadata 360740 --json
BlueStar cli catalog dlc 250900 --json
```

## Instance Management Commands

| Command | Description |
|---|---|
| `instances list [--search <text>] [--status <status>]` | List library instances, optionally filtered by name or status (`Ready`, `NotInstalled`, etc.). |
| `instances show <ref>` | Full instance details (paths, executable, emulator, ReFix version, build ID, playtime, running state). |
| `instances create --app-id <id> [--name <n>] [--install-dir <path>] [--dry-run]` | Create a new library entry for a Steam AppID. If already in the library, returns the existing instance. |
| `instances import <folder> [--name <n>] [--app-id <id>] [--exe <path>] [--dry-run]` | Import an existing game folder into BlueStar. |
| `instances clone <ref> --name <new name> [--dry-run]` | Clone an instance entry into an isolated instance directory. |
| `instances update <ref> [--name <n>] [--launch-args <args>] [--exe <path>] [--dry-run]` | Update display name, launch arguments, or primary executable. |
| `instances launch <ref> [--wait] [--allow-multiple] [--dry-run]` | Launch a game. Use `--wait` to stay attached until exit (required for playtime tracking in scripts). `--allow-multiple` launches an additional copy. |
| `instances kill <ref>` | Stop a game launched by this BlueStar process. |
| `instances delete <ref> --yes [--delete-files] [--dry-run]` | Remove an instance from the library. Files stay on disk unless `--delete-files` is set. |

### Examples

```bash
# Inspect an instance
BlueStar cli instances show "Plants vs. Zombies" --json

# Import a local game folder
BlueStar cli instances import "D:\Games\MyGame" --app-id 70300 --json

# Launch and wait for exit (tracks playtime)
BlueStar cli instances launch "Downwell" --wait --json

# Preview a destructive delete
BlueStar cli instances delete "Old Game" --delete-files --dry-run --json
```

> **Note on fresh catalog entries:** `instances create` creates the library entry, while depot/manifest resolution for fresh catalog items still happens in the GUI catalog flow. Running `downloads start` on an entry without resolved depots returns `no_depots`.
