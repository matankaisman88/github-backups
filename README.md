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

## Email notifications (optional)

After every run an email says whether the Drive file was updated or the run failed.
Add these repository secrets (Gmail example; use an
[app password](https://myaccount.google.com/apppasswords), not your normal password):

| Secret | Value |
| --- | --- |
| `SMTP_USERNAME` | Gmail address that sends the mail |
| `SMTP_PASSWORD` | Gmail app password |
| `NOTIFY_EMAIL` | Optional recipient; defaults to `SMTP_USERNAME` |

Without the first two, the email step is skipped and the backup is unaffected.
