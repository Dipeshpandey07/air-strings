# Air strings

Play strings in the air. Pinch with both hands in front of your camera, pull apart to stretch a glowing string, then flick it with a fingertip to play.

**Play it:** https://dipeshpandey07.github.io/air-strings/

## Controls

- **New string:** pinch with both hands, pull apart, let go. Longer strings sound lower.
- **Play:** flick your index finger across a string.
- **Bend:** pinch the middle of a string and release.
- **Move:** pinch one end and drag it.
- **Touch:** two fingers stretch a string, one finger strums.
- **Mouse:** drag on an empty spot to add a string, move across strings to play. Keys 1 to 9 also play them.

Settings has scales, sounds, a caption and a 9:16 frame for recording vertical clips. The camera picture is processed on your device and isn't uploaded.

## Run it locally

```
python3 -m http.server 8000
```

Open http://localhost:8000. Browsers only allow the camera on localhost or https.

## Credits

Hand tracking is [MediaPipe Hands](https://www.npmjs.com/package/@mediapipe/hands) by Google, under the Apache 2.0 licence. Its files are in `hands/`.
