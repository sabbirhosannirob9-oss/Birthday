# Mafiya — 20 December Birthday House

A mobile-first, first-person 3D birthday experience. This is an immersive full-screen 3D environment rather than a conventional multi-page website.

## Deploy
Open **Settings → Pages → Deploy from a branch**, select `main` and `/ (root)`, then save. Open the published Pages URL on a phone. Serve over HTTPS; ES modules and local media do not work reliably from `file://`.

## Included
- `index.html` — Three.js/WebGL first-person house, interactions, touch controls and Bangla story.
- `assets/images/mafiya-portrait.jpg` — edited portrait used in the celebration-room frame.
- `assets/audio/README.txt` — audio notes. Birthday piano, doorbell, switch and heartbeat are synthesised locally with Web Audio API, so no large music download is needed.

## Personalise
- Replace the portrait at `assets/images/mafiya-portrait.jpg` to change the frame photo.
- Replace the voice audio placeholder path in `index.html` with `assets/audio/voice-note.mp3` and add your own file.
- Replace the Facebook placeholder URL in the drawer interaction with the old birthday-wish post URL.

## Performance
The scene uses lightweight geometry, capped device pixel ratio, limited lighting and no heavy post-processing. 60 FPS is a target, not a guarantee; actual performance depends on the phone, browser and GPU. Three.js is loaded from jsDelivr.