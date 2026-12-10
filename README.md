# MY MOVIE AI COPYRIGHT SCANNER

A lightweight, browser-based preliminary video risk checker with Burmese and English interface text.

**Live website:** https://oosanhlaing1116-ops.github.io/my-movie-ai-copyright-scanner/

## How to use

1. Open the live website in Safari, Chrome, or another modern browser.
2. Choose a video file. For best compatibility, use an MP4 encoded with H.264 video and AAC audio.
3. Answer the footage and music permission questions.
4. Select **Scan Video** and wait for the sampled-frame review to finish.
5. Review the indicators and download the JSON report if needed.

## What it checks

- Reads video metadata and samples up to 24 frames.
- Flags very dark sampled frames as a visual-quality indicator.
- Flags adjacent sampled frames with similar brightness histograms.
- Combines those visual indicators with the user's permission and reuse answers to produce a preliminary questionnaire risk score.

## Important limitations

This project is **not an AI copyright-matching system**. It does not compare video or audio against a copyrighted-work database, and it does not connect to Facebook Rights Manager, YouTube Content ID, or any private rights-management service. Similar frames and dark frames are not evidence of infringement. A low score does not mean a video is copyright-free or safe to publish. The report is informational only and is not legal advice.

## Privacy

The current app is a static client-side website. The selected video is read locally by the browser for preview and frame sampling; the app code does not upload the video to an application server. Do not treat this as a guarantee about browser, device, or hosting-provider telemetry.

## Project files

- `index.html` — the website and scanner interface.
- `README.md` — project overview and usage notes.

## Publishing

The site is configured for GitHub Pages from the `main` branch and repository root. Changes pushed to `main` trigger a Pages deployment.
