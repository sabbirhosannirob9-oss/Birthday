# Mafiya — 20 December Birthday House

A mobile-first, full-screen 3D birthday experience in Bengali. It is designed as a first-person walk through a small house, not a conventional multi-page website.

## Deploy to Cloudflare Pages

1. Open **Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git**.
2. Select `sabbirhosannirob9-oss/Birthday` and branch `main`.
3. Framework preset: **None**.
4. Build command: leave blank.
5. Build output directory: `.` (repository root).
6. Deploy. Open the generated HTTPS URL on a phone.

For an existing Pages project, keep the production branch as `main` and the output directory as `/`. New commits to `main` trigger a new deployment when Git integration is enabled.

## Experience flow

- Night exterior: touch the doorbell, hear the chime, and enter.
- Dark room: turn on the light to reveal the birthday room and start the birthday track.
- Birthday room: portrait, December 20 calendar, cake, candle blow-out (microphone where permitted, touch fallback), and cake-cut interaction.
- Birthday celebration room, followed by a separate cake-cutting room.
- Memory room: three Bengali chapters rendered on the open book's paper pages.
- Gramophone room: voice-note placeholder and a drawer letter linking to the Facebook birthday-wish post.
- Rainy window room: wipe the fogged glass to reveal the Bengali message.
- Midnight balcony: family prayer, infinity wish counter, heartbeat and lantern finale.

## Files and personalisation

- `index.html` — Three.js scene, touch controls, story, sound and interactions.
- `sw.js` — service worker. Cache version is bumped on releases so browsers refresh the app shell.
- `assets/images/mafiya-portrait.jpg` — portrait displayed in the entrance and birthday rooms.
- `assets/audio/Happy_birthday.mp3` — birthday music.
- `assets/audio/Voicemail.mp3` — reserved voice-note filename. **This file is intentionally not included yet.** Upload your recording later using this exact path and filename; the gramophone interaction already points here and handles the missing file gracefully.

The old Facebook birthday-wish post is already linked from the drawer interaction.

## Notes

- Serve over HTTPS. Do not open `index.html` directly with `file://`; browser module imports and microphone permissions need a proper web origin.
- Three.js is loaded from jsDelivr, so the first load needs an internet connection. The service worker caches the same-origin app shell and local media; it does not make the external Three.js CDN fully offline.
- Microphone access depends on browser permission and HTTPS. If unavailable or denied, the on-screen touch fallback still works.
- Performance varies by device and browser. The renderer caps pixel ratio and avoids heavy post-processing, but a real-device walkthrough is still required before calling the experience fully tested.
