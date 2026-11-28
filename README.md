# Torrent To Release

DownloadTester is a GitHub Actions workflow for downloading torrent content, compressing it into a 7z archive, splitting the archive into parts, and publishing those parts as a GitHub Release.

## How It Works

- Runs manually through the GitHub Actions interface
- Accepts a Magnet link, torrent URL, or a local `.torrent` file
- Downloads content using `aria2`
- Compresses the downloaded files with 7-Zip
- Splits the archive into parts of approximately 1.9 GB
- Uploads all parts to a newly created GitHub Release

## Usage

1. Open the **Actions** tab in the repository.
2. Select **Torrent Download, Split 7z and Release**.
3. Provide the torrent source:
   - The filename of an uploaded `.torrent` file, such as `file.torrent`; or
   - A Magnet link or torrent URL.
4. Enter a release name without spaces.
5. Run the workflow.

After the workflow completes, download the archive parts from the **Releases** page.

## Workflow Details

The workflow:

- Uses Ubuntu on GitHub Actions
- Frees additional disk space on the runner
- Installs `aria2` and `p7zip-full`
- Downloads the torrent without continuing to seed
- Creates split 7z files using the `-mx=5` compression level
- Creates a tagged release such as `v-1`

## Requirements

- GitHub Actions must be enabled for the repository.
- The repository must allow the workflow to write repository contents.
- The torrent source must be accessible to the GitHub Actions runner.
