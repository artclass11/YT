# Aset YouTube — Publication Archive

Public-safe index of Aset YouTube publishing activity and approved release packages.

<p align="center">
<a href="https://github.com/artclass11/YT/archive/refs/heads/main.zip"><img alt="Download Source ZIP" src="https://img.shields.io/badge/Download-Source%20ZIP-1F6FEB?style=for-the-badge"></a>
<a href="https://github.com/artclass11/YT/blob/main/content-index.json"><img alt="Open Content Index" src="https://img.shields.io/badge/Open-Content%20Index-4B5563?style=for-the-badge"></a>
<a href="https://github.com/artclass11/YT/tree/main"><img alt="Browse Video Archive" src="https://img.shields.io/badge/Browse-Video%20Archive-0F766E?style=for-the-badge"></a>
<a href="https://www.instagram.com/amormagics/"><img alt="Contact Instagram" src="https://img.shields.io/badge/Contact-Instagram-C13584?style=for-the-badge"></a>
</p>

**Status:** Public archive. Publication status is evidence-based; a queued slot is not proof of publication.

The source ZIP contains project files, not a prebuilt installer. A public API or hosted MCP endpoint is not claimed unless one is explicitly listed above.

**Interested in acquiring, licensing or partnering on this project?** [Contact @amormagics on Instagram](https://www.instagram.com/amormagics/).

## Project documentation

<details>
<summary>Open full setup instructions, technical documentation and project details</summary>

# Aset YouTube — Public Publication Archive

This repository is the public-safe index of Aset YouTube publishing activity.

- Channel: [Aset](https://www.youtube.com/channel/UCyQvyoHocWUexgxuyzRYGXg)
- Central production code and private operational ledger: [artclass11/YOUTUBE](https://github.com/artclass11/YOUTUBE)
- Daily index: [content-index.json](content-index.json)
- Dated publication reports: `YYYY-MM-DD/publishing-status.json`

Only public-safe metadata and final assets that have passed the DOCS release process may be placed here. This repository must never contain credentials, OAuth tokens, private customer data, unpublished third-party content, or unapproved media.

A status of `no_publication` or `blocked` means no video was approved or uploaded. Planned slot times are not Buffer bookings.

## Automated delivery

The complete public media and Buffer publishing contract is in [AUTOMATION_PIPELINE.md](AUTOMATION_PIPELINE.md). Release-ready packages live under dated folders; each format contains its MP4, thumbnail, captions, description, manifest, technical QA report and public rights manifest.

- Direct video URLs use `raw.githubusercontent.com`, never GitHub preview pages.
- [Validation workflow](.github/workflows/validate-public-media.yml) checks approved packages after commits.
- [Validator](scripts/validate_public_media.py) checks exact hashes, file integrity, MP4 streams, full decode and anonymous direct-download access.
- Only the authorized Aset publishing automation may submit approved assets to Buffer. The public repo is not permission to publish create-only brand lanes.
- Unapproved drafts, secrets, credentials and private reviewer evidence do not belong in this public repository.


</details>
