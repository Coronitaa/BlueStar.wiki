# Downloads & Depots

BlueStar CLI exposes the full download queue and depot inspection pipeline, synced with the same exact-manifest sizing and phase tracking used by the desktop UI.

## Commands

| Command | Description |
|---|---|
| `depots list <ref>` | List depots for an instance: `depotId`, `manifestId`, `sizeBytes` (exact installed size), `downloadSizeBytes`, platform, architecture, and `preselected` status. |
| `downloads list` | Active and queued jobs with `status`, `phase`, `percentage`, `downloadedBytes`, `totalBytes`, and speed. |
| `downloads history` | Completed, failed, and canceled download history. |
| `downloads start <ref> [--depots <id,id>] [--wait] [--progress] [--dry-run]` | Start downloading an instance. `--depots` filters to specific depot IDs (comma-separated). `--wait` blocks until completion and exits non-zero on failure. `--progress` streams 1-second phase updates to stderr. |
| `downloads pause <ref> [--dry-run]` | Pause an active download. |
| `downloads resume <ref> [--dry-run]` | Resume a paused download. |
| `downloads retry <ref> [--dry-run]` | Retry a failed download. |
| `downloads cancel <ref> [--dry-run]` | Cancel a download. |
| `downloads clear-completed [--dry-run]` | Remove finished jobs from the active queue list. |

## Download Phases & Exact Sizing

Progress is reported per operation phase:
- `Preparing` — calculating exact installed/download bytes from local manifests and connecting to Steam
- `Manifests` — automatically acquiring any missing depot manifests before downloading
- `Downloading` — downloading and writing chunks (percentage tracks exact manifest bytes, never jumping mid-download)
- `Validating` — verifying existing files on disk
- `Installing` — finalizing emulator, Import DLCs, presets, and shortcuts

When `--progress` is enabled, one status line per second is written to **stderr** (keeping **stdout** 100% clean for `--json`):

```text
[Preparing] 0.0%  Preparing  0/51584086 bytes  Manifests ready; exact download size calculated.
[Downloading] 98.0%  24.3 MB/s  50535510/51584086 bytes  main.pak
```

## Example Workflow

```bash
# 1. Inspect available depots and their exact sizes
BlueStar cli depots list "Plants vs. Zombies" --json

# 2. Download only the Windows depot, wait for completion, stream progress to stderr, and get pure JSON on stdout
BlueStar cli downloads start "Plants vs. Zombies" --depots 3591 --wait --progress --json
```
