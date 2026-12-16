# Peek-A-Pupil

A monstrous eye follows your hand through the webcam. Make a fist to shut it. Open your hand and it starts watching again.

**[Try Peek-A-Pupil](https://peek-a-pupil.apoorvdarshan.com)** · [Watch the demo](#demo) · [Source on GitHub](https://github.com/apoorvdarshan/peek-a-pupil)

Allow camera access, then hold one open hand in view. Use **☰** to bring up the gesture guide or **🔇** beside the title to start the optional horror soundtrack. Press the music button again to pause it.

| Gesture | What the eye does |
| --- | --- |
| Show an open palm | Opens |
| Move your hand across the frame | Follows your wrist |
| Point your index finger up and curl the other fingers | Turns its pupil red |
| Hold a fist | Stays shut until you uncurl your fingers |
| Move your hand out of view | Closes until it sees your hand again |

## Demo

https://github.com/user-attachments/assets/362996dc-bfef-4da6-a0b9-5cb139f1660c

## Run locally

The app is plain HTML, CSS and JavaScript. With Git and Python 3 installed, serve it locally without a build step:

```sh
git clone https://github.com/apoorvdarshan/peek-a-pupil.git
cd peek-a-pupil
python3 -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000 and allow camera access. Keep an internet connection for MediaPipe, fonts, icons and the embedded YouTube player.

## How the eye follows you

MediaPipe Hands processes webcam frames in the browser and tracks one hand at a time. [The gesture code](script.js) mirrors the wrist position horizontally to match the camera preview and limits the pupil’s travel to a quarter of the eye’s width.

The fist check compares fingertip distances from the wrist with the size of your palm. Pointing depends on which fingertips sit above their middle joints. If the pupil won’t turn red, try pointing toward the top of the frame instead of straight at the camera.

Made by [Apoorv Darshan](https://github.com/apoorvdarshan) · [MIT License](LICENSE)
