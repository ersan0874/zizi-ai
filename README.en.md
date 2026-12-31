<h1 align="center">Zizi — Persian Auto Subtitles</h1>

<p align="center"><b>You talk, Zizi writes the subtitles; no manual typing.</b></p>

<p align="center"><b>English</b> · <a href="README.md">فارسی</a></p>

<p align="center">
  <img alt="Status: live" src="https://img.shields.io/badge/status-live%20at%20zizi--ai.ir-green">
  <img alt="Persian subtitles" src="https://img.shields.io/badge/subtitles-Persian-yellow">
  <img alt="TinyASR" src="https://img.shields.io/badge/engine-TinyASR%20fa-blue">
  <img alt="5 free minutes" src="https://img.shields.io/badge/start-5%20free%20minutes-brightgreen">
  <img alt="Built by Toraj Mohseni" src="https://img.shields.io/badge/by-Toraj%20Mohseni-blue">
</p>

![Zizi home page](assets/home.jpg)

Foreign tools do not get along with Persian; half-spaces disappear and words fall apart. Zizi was built for this language from the start: it listens to your video, writes its Persian subtitles word by word with timing for every word, keeps an editor at hand, and hands you a finished video or a subtitle file at the end.

No app to install, on phone and computer. Try it now with five free minutes: [zizi-ai.ir](https://zizi-ai.ir)

Built by [Toraj Mohseni](https://torajmohseni.ir)

## Contents

- [Features](#features)
- [Quick start](#quick-start)
- [How to use](#how-to-use)
- [Gallery](#gallery)
- [Technology and architecture](#technology-and-architecture)
- [Status and roadmap](#status-and-roadmap)
- [FAQ](#faq)
- [Contributing and license](#contributing-and-license)

## Features

- **Writes Persian correctly** — formal speech and everyday conversation alike, with correct half-spaces and punctuation.
- **Every word, right on time** — the word being spoken lights up at that moment, the style you see in popular reels.
- **The audio waveform is in front of you** — drag each subtitle's start and end along the waveform.
- **What you see is what you get** — subtitle size, color, position and outline in the preview are exactly what lands in the final file.
- **Output your way** — finished video from 720p to 4K, green or transparent background for editing, an SRT file, and a ready Premiere package.
- **Varied styles** — from word-by-word reel subtitles to a simple, readable line for teaching.
- **Nothing to install** — on phone and computer, straight from the browser.

Who is it for? Content creators publishing daily reels without hours of typing; teachers and courses whose students follow the lesson even without sound; businesses whose message must read in silence too; and editors who take the Premiere package and only swap in the original video.

## Quick start

There is nothing to install or download; Zizi is online:

1. Go to [zizi-ai.ir](https://zizi-ai.ir) and create an account — the first five minutes are free, no bank card needed.
2. Upload your video and receive its Persian subtitles.

If you need more, buy a minute pack that never expires, or take a monthly subscription.

## How to use

1. **Upload the video** — from phone or computer; each video up to 500 MB and 15 minutes.
2. **Zizi listens and writes** — Persian speech becomes text, and every word sits at its own point in time.
3. **Take a look and export** — change a word or the subtitle style right there, then download the finished video, the SRT file, or the Premiere package.

## Gallery

![A content creator's vertical video](assets/creator.jpg)
*A content creator's vertical video — the format Zizi's word-by-word subtitles were built for*

![Zizi updates page](assets/updates.jpg)
*The updates page — every important Zizi improvement, like the faster subtitle engine, is announced here*

![Updates page on mobile](assets/mobile-updates.jpg)
*Updates on mobile — the same page, sized for the phone*

![Mobile version](assets/mobile.jpg)
*Mobile version — free start and video upload, straight from the phone with nothing to install*

## Technology and architecture

Zizi's default transcription engine is Persian TinyASR, a fast model tuned for this language that prepares subtitles several times faster than before. If it cannot handle a file somewhere, the Whisper engine steps in as a fallback so the user's work never stalls. Word-by-word timing, the waveform editor, and the video and SRT exports all happen inside the service; the user installs nothing.

```mermaid
flowchart LR
    A[Upload video] --> B[Persian TinyASR engine]
    B -. fallback .-> C[Whisper]
    B --> D[Subtitle and waveform editor]
    C --> D
    D --> E[Finished video / SRT / Premiere package]
```

## Status and roadmap

- **Status:** live and open to the public at [zizi-ai.ir](https://zizi-ai.ir), starting with five free minutes.
- **Recent:** the Persian TinyASR engine became the default and subtitling is several times faster than before; details on the [updates page](https://zizi-ai.ir/updates).
- **Next:** a public API is planned so other programs can send video automatically and receive subtitle files; it is not released yet.

## FAQ

**Do I need to install anything?**
No. Zizi works on phone and computer, straight from the browser.

**What does starting cost?**
The first five minutes are free and need no bank card. After that you take a minute pack (no expiry date) or a monthly subscription.

**How big can each video be?**
Up to 500 MB and 15 minutes per video.

**What outputs do I get?**
A finished video from 720p to 4K, a green or transparent background for editing, an SRT file, and a ready Premiere package.

**What if a word is written wrong?**
The editor is at hand; fix the text, the timing on the waveform, and the subtitle style right there, then export.

**Does it have an API?**
Not yet; a public API is planned and will be announced on the updates page when ready.

## Contributing and license

Zizi is a live service and its code is not published in this repo; this page introduces the product. If you have an idea, a bug, or a suggestion, message us through [zizi-ai.ir](https://zizi-ai.ir) itself.

Built by [Toraj Mohseni](https://torajmohseni.ir) — try your five free minutes now: [zizi-ai.ir](https://zizi-ai.ir)
