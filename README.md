# hostit

A single-file HTML app for deploying static websites — upload files, a folder, or a `.zip`, pick a domain, and get a shareable link.

## Features

- **Deploy** — upload individual files, a folder, or a `.zip`, choose an entry HTML file, and pick a domain name (or leave it blank for a random one). Every domain ends in `-hostit`.
- **Library** — a searchable list of every site that's been deployed.
- **Edit** — rename a site's domain or swap in new files.
- **Delete** — take a site down.
- **View** — deployed sites render in a sandboxed iframe at `?site=your-domain-hostit`.

Only the person who deployed a site can edit or delete it. Anyone can view a site.

## Usage

Open `index.html`. From the Library page, tap **Deploy** to upload a new site. Give it a domain name or leave the field blank for a randomly generated one, pick which HTML file should load first, and tap **Deploy**. You'll get a link back to share.

## Files

- `index.html` — the app
- `LICENSE` — MIT license

## Dependencies

- [JSZip](https://stuk.github.io/jszip/) (MIT license), loaded from cdnjs, used to read `.zip` uploads.
