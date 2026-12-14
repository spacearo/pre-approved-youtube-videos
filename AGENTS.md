# Pre-Approved YouTube Video List

This is a personal distraction blocker companion. It lets the owner watch videos they approved ahead of time while normal YouTube browsing and the YouTube app are blocked. Maintain the existing single-page site for iPhone and Windows.

## Approved playlist

- The sole approved playlist is `PLdJXwy8HTZzE`. Keep that ID fixed. Do not add playlist selection, support for other playlists, or a way to enter arbitrary video IDs.
- Treat the approved playlist as the source of truth. Reject an export that identifies a different playlist. Preserve compatibility with existing saved data and supported exports.
- Keep search limited to the approved video list. Do not add YouTube search, Shorts, recommendation feeds, unrestricted browsing, or links from the viewing flow into general YouTube browsing.

## Loading and saving videos

- Manual JSON import is required. It must work independently of YouTube synchronization and without an API key. The owner's iPhone blocker can prevent playlist sync even when individual videos can still play. Keep the import control and the instructions for obtaining a full export from [YouTube Tools](https://yttools.pulkitgarg.dev/youtube-playlist-to-json).
- Load every valid video in the playlist order, including entries beyond 200. Show accurate titles and thumbnails where available.
- Save the approved list locally and restore it on reload without calling YouTube's playlist API. Preserve the saved list if an import or sync fails. A partial sync must never replace a complete list or replace accurate imported titles with placeholders.
- Keep direct synchronization available when the necessary YouTube endpoints are reachable. Viewing the saved list and importing JSON must work when those endpoints are blocked. Keep API keys and credentials out of committed client-side source.

## Playback and interface

- Embed the selected video by its exact ID at `https://www.youtube-nocookie.com/embed/VIDEO_ID`. Avoid playlist parameters that can cause the wrong entry to play. Keep selection, jump-to-number, Previous, and Next within the approved list.
- Do not send viewers to the regular YouTube website for playback or automatically advance into unrelated recommendations. Handle blocked, deleted, private, or embed-restricted videos gracefully. Respect YouTube playback restrictions.
- Preserve the simple mobile-friendly interface and existing working features. Use the existing repo and site. Do not introduce paid services without permission.

## Verification and deployment

- Inspect the current code and identify the cause before making targeted changes. Preserve existing user data.
- Verify a full JSON import, cache restoration, accessible and blocked sync, title and thumbnail handling, selection and navigation, entries beyond 200, malformed or missing metadata, and exact-ID embed URLs. Check the iPhone-sized layout and use browser tests where possible. Report whether playback with the actual iPhone blocker was verified.
- Deploy approved website changes to the existing [GitHub Pages site](https://spacearo.github.io/pre-approved-youtube-videos/) from the [existing repository](https://github.com/spacearo/pre-approved-youtube-videos). Verify the live site after deployment and report what changed, what was tested, and whether it is live.
