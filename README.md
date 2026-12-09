# NIHA — Music Page

A static music page for the track **NIHA**, using the supplied cover and the audio file from the earlier ESHGHE ABADIM upload.

## Files
- `index.html` — responsive music player
- `cover.webp` — album artwork (upload this file)
- `song.m4a` — audio track (upload this file)

## Publish with GitHub Pages
The workflow in `.github/workflows/pages.yml` deploys the repository to GitHub Pages whenever a commit is pushed to `main`.

In GitHub, open **Settings → Pages** and confirm the source is **GitHub Actions** if it is not already selected. Then wait for the **Deploy static site to GitHub Pages** workflow to finish.

Expected site address:
https://classline-com.github.io/eshghe-abadim/

## Important
The audio starts after the visitor presses Play because browsers generally block autoplay. The QR code should point to the published URL above only after the page is live and the cover/audio files have been uploaded.
