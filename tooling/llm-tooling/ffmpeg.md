# ffmpeg

- **Purpose:** audio/video processing, frame extraction
- **Tier:** S
- **Use for:** extracting frames from video for vision, audio extraction, conversion, trimming
- **Prefer over:** nothing comparable

## Details
- Frames: `ffmpeg -i in.mp4 -vf fps=1 -q:v 3 frames/%04d.jpg`; single frame: `-ss 00:01:00 -frames:v 1`
- Audio: `ffmpeg -i in.mp4 -vn -ac 1 -ar 16000 out.wav`
- `ffprobe -v error -show_format -show_streams -of json f.mp4` for info
- Add `-hide_banner -loglevel error` to keep output small

## Install
- `sudo apt install ffmpeg`
- `brew install ffmpeg`

## Instruction snippet
```md
- Inspect video with `ffprobe -v error -show_format -show_streams -of json <f>`; extract frames with `ffmpeg -hide_banner -loglevel error -i <f> -vf fps=1 frames/%04d.jpg`.
```
