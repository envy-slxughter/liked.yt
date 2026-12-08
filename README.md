# liked.yt

A quiet, single-page home for the music you save on YouTube Music. Sign in with Google, pick a playlist, and listen or export it. Everything lives in **one `index.html`** — no build step, no backend, no database.

![liked.yt preview](og-image.png)

## What it does

- **Google sign-in** through Google Identity Services with the read-only `youtube.readonly` scope
- Lists your playlists from the YouTube Data API, with **Liked Music** as the first card
- Reads every track in a playlist, following `nextPageToken` pagination
- Plays full-length audio through the hidden YouTube IFrame Player API
- Search, shuffle, next/previous, volume, a scrubbable progress bar, and auto-advance
- Deep links such as `#track=VIDEO_ID` and a copyable share link
- Exports the open playlist as `.m3u`, `.json`, or `.csv`, plus a copyable `yt-dlp` command
- Keyboard shortcuts: `/` to search, `Space` to play or pause, `←` / `→` to seek
- **Preview Demo** mode with sample playlists, so the UI works before you add a Client ID

Nothing is uploaded or stored: the OAuth token stays in memory for the tab's lifetime and is revoked when you sign out.

## Setup

### 1. Create an OAuth client

1. Open [Google Cloud Console](https://console.cloud.google.com/) and create (or pick) a project.
2. **APIs & Services → Library → YouTube Data API v3 → Enable.**
3. **APIs & Services → OAuth consent screen**: choose *External*, fill in the app name and your email, and add your own Google account as a **test user** while the app is in testing.
4. **APIs & Services → Credentials → Create credentials → OAuth client ID → Web application.**
5. Under **Authorized JavaScript origins** add every URL you serve the page from, without a trailing slash:
   - `http://localhost:3000` while developing
   - `https://YOURNAME.github.io` for GitHub Pages
6. Copy the client ID.

### 2. Paste it into the page

At the top of the inline script in `index.html`:

```js
const GOOGLE_CLIENT_ID = "YOUR_GOOGLE_CLIENT_ID";
```

Replace the placeholder with your client ID. That's the only edit needed — no secrets, since a web client ID is public by design.

### 3. Publish

Drop `index.html` and `og-image.png` in a GitHub Pages repository (or any static host). The origin you added in step 5 must match the page's URL exactly, including `https` and any subdomain.

Until you add a real client ID, the landing screen explains what's missing and **Preview Demo** opens sample playlists so you can test the whole interface.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The entire app: markup, styles, Google auth, YouTube API calls, player, exports |
| `og-image.png` | Social sharing image for OpenGraph/Twitter cards |
| `README.md` | This file |

## Notes and limits

- **Quota.** The YouTube Data API gives each project 10,000 units a day. Reading playlists costs 1 unit per call and reading track details costs 1 unit per 50 tracks, so normal use is far below the limit. Exhausting it shows a clear message and resets at midnight Pacific.
- **Private playlists** are readable only by the signed-in owner, which is exactly how this app reads them.
- **Liked Music** shows up to the 5,000-item cap YouTube applies to that playlist.
- **Durations** come from `videos.list`, so they are exact; if that call fails the column shows `—:—` and fills in as tracks play.
- **Embedding.** Some tracks block playback in an embedded player. The app skips to the next one and keeps the YouTube Music link on each row.
- **Access tokens** last about an hour. When one expires the app returns to the landing screen and asks you to sign in again; nothing is stored in `localStorage`.

## Local preview

Serve the folder over HTTP rather than opening the file directly, because Google sign-in requires a real origin:

```sh
python3 -m http.server 3000
```

Then open `http://localhost:3000`.
