# Output, Exit Codes & Safety

## JSON Output (`--json`)

Every command accepts `--json` (before or after the command verb). Internal logs and download engine output (`DepotDownloaderMod`) are isolated from stdout so stdout always contains a single valid JSON document.

### Success Envelope (stdout)

```json
{
  "ok": true,
  "command": "instances list",
  "data": {
    "count": 2,
    "instances": []
  }
}
```

### Error Envelope (stderr)

```json
{
  "ok": false,
  "command": "instances show",
  "error": {
    "code": "instance_not_found",
    "message": "No instance matches 'unknown'. Run 'instances list' to see the library.",
    "details": null
  }
}
```

Without `--json`, commands print concise human-readable text.

## Exit Codes

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` | Runtime or operation error (e.g. download failed, `blu_required`, `no_depots`) |
| `2` | Usage error, invalid argument, or `confirmation_required` (missing `--yes`) |
| `3` | Not found or ambiguous instance reference |

## Safety Guards

- **Preview with `--dry-run`:** Mutating commands (`instances create/import/clone/update/launch/delete`, `downloads start/pause/resume/retry/cancel/clear-completed`, `emulator deploy/uninstall`, `refix update-outdated`, `dlc install/uninstall`, `mods install/uninstall`, `shortcuts add`) accept `--dry-run` and change nothing when set.
- **Explicit Confirmation (`--yes`):** Destructive commands (`instances delete`, `emulator uninstall`, `mods uninstall`, `dlc install`, `dlc uninstall`, `refix update-outdated`) refuse to run without `--yes` and return exit code `2` (`confirmation_required`).
- **Delete Safety:** `instances delete <ref> --yes` removes only the library entry and keeps game files on disk unless `--delete-files` is passed. `--delete-files` refuses to delete a filesystem root or user home directory.
- **Secret Protection:** API keys and BLU codes are never accepted as CLI arguments (so they never leak into shell history or process listings). `settings show` only reports whether an API key is configured, and `settings set` uses a strict non-secret whitelist.

## Instance References (`<ref>`)

Any command taking `<ref>` accepts:
1. The instance **GUID** (exact match)
2. The **exact game name** (case-insensitive)
3. A **unique case-insensitive substring** of the game name

If a substring matches multiple instances, the command exits with code `3` (`ambiguous_instance`) and lists all matching candidates in `error.details.candidates`.
