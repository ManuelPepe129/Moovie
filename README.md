# Moovie

<img src="data/logo_tesina.jpg" alt="Moovie and Politecnico di Torino logos" width="600">

Moovie controls video playback in VLC with your face and hands, using only a webcam: no mouse or keyboard.
It was developed for the Image Processing and Computer Vision course (2020/2021) as an experiment in multimodal interaction.

## Features

- **Automatic pause**: the video pauses when your face leaves the frame or you keep your eyes closed for a few seconds, and resumes when you are back.
- **Play and pause by gesture**: close your hand to pause, open it to resume.
- **Volume control**: with only thumb and index finger extended, the distance between their tips sets the volume. Move your hand out of the control area to keep the current value.

Hand gestures are read only inside a region of interest, the yellow box in the top-left corner of the camera view, to avoid accidental input.

## How it works

- **Face and eyes**: OpenCV Haar cascade classifiers, applied to each frame after contrast equalization (CLAHE).
- **Hand tracking**: MediaPipe Hands, which returns 21 landmarks per hand.
- **Gestures**: a finger counts as open or closed based on the position of its tip relative to its lower joints.
- **Volume**: the thumb-index distance is normalized by the wrist-to-pinky-base distance, so the value stays almost constant as you move closer to or farther from the camera.

| File | Role |
| --- | --- |
| `main.py` | Main loop and gesture logic |
| `detector.py` | Face and eye detection |
| `HandTracking_MediaPipe.py` | Hand detection and landmarks |
| `VLCPlayer.py` | Wrapper around python-vlc |
| `videocapture.py` | Webcam capture and preview window |

## Getting started

Requirements:

- A webcam
- [VLC media player](https://www.videolan.org/vlc/)
- Python 3.10

```bash
pip install numpy matplotlib opencv-python mediapipe==0.10.21 python-vlc
python main.py path/to/video.mp4
```

Without an argument, the sample video `videos/videoplayback.mp4` is played.

For reliable detection, use a well-lit room with the light in front of you, sit about half a meter from the screen and keep one hand free.

## Possible improvements

- A minimal overlay that appears only while a command is being given and shows its effect.
- More gestures, for example for playback speed and subtitles.

## Authors

- Manuel Pepe
- Marco Cupelli
