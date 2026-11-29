# Torrent To Release

[![Torrent Download, Split 7z and Release](https://github.com/MohamedAshref371/TorrentToRelease/actions/workflows/split_upload.yml/badge.svg)](https://github.com/MohamedAshref371/TorrentToRelease/actions/workflows/split_upload.yml)

A manual GitHub Actions workflow that downloads torrent content, compresses it into a 7z archive, splits the archive into upload-sized parts, and publishes those parts to a GitHub Release.

## How It Works

1. **Receive the torrent source** — supply a Magnet link, torrent URL, or the filename of a `.torrent` file already in the repository.
2. **Download** — `aria2` downloads the content, stops after a maximum of 10 minutes, and does not continue seeding.
3. **Compress** — 7-Zip creates a multithreaded archive using compression level `mx=3`.
4. **Split** — the archive is divided into approximately 1.9 GB parts.
5. **Release** — every `.7z.*` part is uploaded to a new GitHub Release.

## Usage

1. Open the repository's **Actions** tab.
2. Select **Torrent Download, Split 7z and Release**.
3. Click **Run workflow** and enter:

   | Input | Description | Default |
   |---|---|---|
   | `torrent_source` | Magnet link, torrent URL, or repository `.torrent` filename | `file.torrent` |
   | `release_name` | Archive/release name using letters, digits, `.`, `-`, or `_` | `archive` |

4. Wait for the workflow job to finish.
5. Open **Releases** and download the parts, whose names end in `.7z.001`, `.7z.002`, and so on.

A local torrent file can be placed in the repository and referenced by filename, as `file.torrent` is in this repository. External torrent links and Magnet links are also accepted.

## Restore the Archive

After downloading every part, combine and extract the archive with 7-Zip:

```bash
7z x archive.7z.001
```

Replace `archive` with the `release_name` used in the workflow.

## Workflow Details

- Runs manually with `workflow_dispatch`.
- Runs on `ubuntu-latest`.
- Removes unused runner software and Docker images before processing to recover disk space.
- Installs `aria2` and `p7zip-full`.
- Validates `release_name` before downloading or processing files.
- Archives repository contents under `work/` using `7z a -t7z -mx=3 -mmt=on -v1900m`.
- Creates a release tag in the form `v-<GitHub run number>`.
- Sets the release title to `<release_name> (Parted)`.
- Requires `contents: write` permission and publishes each matching archive part automatically.

## Requirements

- GitHub Actions must be enabled.
- The workflow must retain **read/write repository contents** permission.
- The torrent source must be reachable from the GitHub-hosted runner.
- Enough runner disk space must remain after downloading and temporary extraction of the torrent content.

> **Important:** Downloading or distributing copyrighted content without authorization may be illegal. Use this workflow only with material you own or are permitted to share.
