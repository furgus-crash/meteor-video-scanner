# Meteor Scanner

Find meteors in security camera footage, then turn the best ones into a single shareable video.

Meteor Scanner is a single-file web app. You give it the video clips from a night-sky camera (it was built around the **Wyze Cam v2**), it scans every clip for short bright streaks, and it shows you a list of candidate meteors. You check each one, tick the real ones, and download one combined video of your night's meteors.

**Try it here: https://furgus-crash.github.io/meteor-video-scanner/**

<p align="center">
  <img src="screenshot.jpg" alt="Meteor Scanner screenshot showing the clip drop zone, scan settings and review controls" width="520">
</p>

## Privacy

Everything runs in your web browser on your own computer. Your videos are never uploaded anywhere. The page has no server, no tracking and no outside code to download.

## Features

- Scans hours of footage by playing the clips back and comparing frames
- Reports the time of each candidate to a tenth of a second
- Shows a frame for each candidate with a box around the streak
- Watch Clip button to confirm each candidate by eye
- Ignores long-lasting events (planes, satellites) and things that stay in one place (clouds, lit edges, house corners)
- Tick the real meteors and build one video with a few seconds before and after each
- Exports the video as MP4 (or WebM, depending on your browser) for sharing
- Exports the list of candidate times as a CSV file
- Built-in user guide (button at the top right)
- One HTML file, no installation, no dependencies

## Quick start

1. Open the link above in a current **Chrome** or **Edge** browser.
2. Copy the hour folders you want from your Wyze SD card to your computer.
3. Drag one or more hour folders into the dashed box.
4. Press **Scan clips** and keep the tab in front until it finishes.
5. Press **Watch clip** on each candidate and tick the real meteors.
6. Press **Make video from N selected**, then use the **Download** link.

### Folder layout

Wyze cameras save one-minute clips on the SD card in folders by date and hour:

```
record/
  20261214/
    03/
      00.mp4
      01.mp4
      ...
    04/
      00.mp4
      ...
```

Drag in the hour folders (for example `03` and `04`), or the whole date folder. The app reads the hour from the folder name and the minute from the file name, so a hit 18 seconds into `04/26.mp4` is reported as 04:26:18. If your files use different names, the scanner still works but labels hits by file name.

## Settings

| Setting | What it does |
|---|---|
| Sensitivity threshold | Lower finds fainter meteors but gives more false hits. Raise it if you get too many strays. |
| Minimum streak length | Streaks shorter than this many pixels are ignored. |
| Longest event to keep | Events lasting longer than this (in seconds) are treated as planes or satellites. |
| Scan speed | Playback speed during scanning. 4x is a good balance. Use 1x or 2x if short meteors are being missed. |
| Ignore the four corners | Skips the corners where the camera's timestamp and logo overlays appear. |
| Seconds before and after | How much footage to include around each meteor in the final video. |

## How it works

1. Each clip is played in the browser and every frame is shrunk to 480 x 270 grayscale.
2. A fast-moving average of past frames is used as the background, so stars, fixed lights and slow brightness changes fade out.
3. Pixels much brighter than the background are marked. Pixels that stay marked for several frames in a row are treated as steady features and ignored.
4. The marked pixels are checked for a thin, straight streak of a minimum length.
5. Streaks that appear in consecutive frames are grouped into one event. Events that last too long, or that keep repeating in the same spot, are dropped.
6. The remaining events become candidates. For the final video, each selected clip segment is played back onto a canvas and recorded with the browser's built-in video recorder.

## Tips for good results

- **Point the camera at open sky.** Rooflines, trees and lit edges cause most false hits.
- Test on one minute you know contains a meteor before running a long scan.
- Keep the browser tab in front while scanning or building a video. Browsers slow down background tabs.
- Night mode footage is black and white and noisy, so very faint meteors can be missed.
- Expect a few false hits from insects near the lens, reflections, or passing headlights. Reviewing candidates by eye is part of the process.

## Requirements

- A current desktop browser: **Chrome or Edge** recommended. Safari may work. Firefox may not play the camera's H.264 files.
- Video clips in `.mp4` format

## Limitations

- Tuned for the Wyze Cam v2 and similar fixed night cameras. Other cameras may need different settings.
- Scanning plays the video, so it takes real time. At 4x speed, an hour of footage takes about 15 minutes.
- Video export records in real time, so a 40-second video takes about 40 seconds to build.
- A meteor right at the end of a one-minute clip will have a shorter trailing pad, because clips are not stitched together.
- Safari and some browsers only export WebM, which some social media apps need converted to MP4.

## Run it yourself

**On your computer:** download `index.html` and open it in Chrome or Edge. Nothing else is needed.

**On GitHub Pages:**

1. Put `index.html` in a public repository.
2. Go to **Settings**, then **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/ (root)**, and click **Save**.
4. After a minute or two, your site is live at `https://YOUR-USERNAME.github.io/YOUR-REPO/`.

## Troubleshooting

| Problem | What to try |
|---|---|
| GitHub Pages shows a 404 | Make sure you clicked **Save** on the Pages settings screen, and that the file is named exactly `index.html` at the top level of the repo. |
| Scan clips is greyed out | No clips were found. Drag in folders that contain `.mp4` files. |
| Scan stalls or skips clips | Use Chrome or Edge, and keep the tab in front. |
| Too many false hits | Raise the sensitivity threshold, and aim the camera at sky only. |
| Real meteors are missed | Lower the threshold, use 1x or 2x speed, and check the minimum streak length. |
| Video will not build | Use current Chrome or Edge. Keep the tab in front until it finishes. |

## Built with

Plain HTML, CSS and JavaScript. It uses the browser's canvas, `requestVideoFrameCallback` and `MediaRecorder` features, with no libraries. Built with AI assistance from Claude.
