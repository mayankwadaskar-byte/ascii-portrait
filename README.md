# ASCII Portrait

Turn any photo, or your live camera, into living ASCII art made of thousands of drifting characters.

![ASCII Portrait demo](demo.gif)

**Live site:** https://mayankwadaskar-byte.github.io/ascii-portrait/

## Features

- **Welcome screen** with a scrambling title and loading bar, then an Enter button
- **Upload, drag and drop, or paste** any photo and watch it rebuild itself out of characters
- **Live camera mode** turns your webcam into moving ASCII art in real time, with one-tap capture
- **6 sample pictures** (moon, city, sunset, galaxy, sunflower, heart), all drawn in code
- **6 character styles:** Classic, Blocks, Dots, Binary, Matrix and Stars
- **5 ink colours**, including full photo colour
- **Tap effects:** swirl, dust and melt, plus a "push" effect when you move over the picture
- **Before/after compare slider** to see the real photo next to the ASCII version
- **Save & share:** download a PNG, record an 8-second 9:16 video clip for stories, share on your phone, or copy the art as plain text
- **Your portraits gallery** keeps your last 8 pictures in your browser for next time
- **Daily theme:** a new style and colour combination every day
- **Sound effects** made in code (soft typing ticks and whooshes), with a mute button
- **Remembers your settings** between visits
- **First-visit tips**, zoom and pan, full screen, and a mobile-friendly layout

Your photos never leave your device. Everything runs in the browser.

## Built with

Plain HTML, CSS and JavaScript in one file, with no frameworks or libraries.

- **Canvas 2D** for drawing, using a pre-rendered glyph atlas so ~18,000 characters animate smoothly
- **Image processing:** luminance, auto-levels (1st–99th percentile stretch) and an unsharp mask, so faces stay crisp
- **A simple particle system:** each character springs toward its target position, and settled characters are cached on a separate layer so only moving ones are redrawn
- **Web Audio API** for sounds generated from filtered noise
- **MediaRecorder** for video clips, **getUserMedia** for the camera, and **localStorage** for the gallery and settings

## Run it locally

Download `index.html` and open it in Chrome, Edge, Firefox or Safari. The camera needs `https` or `localhost`, which GitHub Pages provides.

## Put it on GitHub Pages

1. Create a new public repository called `ascii-portrait`.
2. Upload `index.html`, `README.md` and `demo.gif`.
3. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then press **Save**.
4. After about a minute, your site is live at `https://mayankwadaskar-byte.github.io/ascii-portrait/`.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `+` / `-` | Zoom in / out |
| `0` | Reset zoom |
| `F` | Full screen |
| `C` | Compare slider |
| `Esc` | Close menus / exit full screen |

## Author

Made by **Mayank Wadaskar**, a B.Tech CS (AI/ML) student at Newton School of Technology.

[GitHub](https://github.com/mayankwadaskar-byte) · [LinkedIn](https://www.linkedin.com/in/mayank-wadaskar-a32655429/)
