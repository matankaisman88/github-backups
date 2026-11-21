# github-backups

A GitHub Actions workflow (`.github/workflows/backup-to-drive.yml`) backs up every
repository you own to Google Drive, daily at 02:00 UTC, and can also be run by hand
from the Actions tab.

Each run clones every repository with `--mirror`, writes a verified `git bundle`
(all branches and tags), packs the bundles into
`all_repos_backup.tar.gz`, and uploads it to `GitHubBackups/` in Google Drive,
replacing the previous file. Only the latest backup is kept (Drive keeps earlier
versions of the file for a limited time under "Manage versions").

## Required secrets

| Secret | Value |
| --- | --- |
| `BACKUP_GH_TOKEN` | Classic personal access token with the `repo` scope |
| `RCLONE_CONFIG_DATA` | Full contents of an `rclone.conf` with a Drive remote named `gdrive` |

## Restore

```bash
# 1. Download an archive from Google Drive (or: rclone copy gdrive:GitHubBackups/<file> .)
mkdir restore && tar -xzf all_repos_backup.tar.gz -C restore

# 2. Clone any repository from its bundle (owner/repo is stored as owner__repo)
git clone restore/<owner>__<repo>.bundle <repo>

# 3. Optional: push everything to a new remote
cd <repo>
git remote set-url origin https://github.com/<owner>/<new-repo>.git
git push --mirror origin
```

Check a bundle without cloning it: `git bundle verify <owner>__<repo>.bundle`.
