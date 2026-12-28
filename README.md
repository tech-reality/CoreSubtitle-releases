<h1><img src="assets/app-icon.png" alt="" width="48" height="48" align="absmiddle"> CoreSubtitle</h1>

**A fast, free .srt and .vtt subtitle editor for Apple silicon Macs.** Open a subtitle file, fix the words and the timing, and save it. Add the video to see each subtitle on the picture and line it up with the sound. It works on your Mac. No account, no subscription.

### [Download CoreSubtitle 0.4.5 (free)](https://github.com/tech-reality/CoreSubtitle-releases/releases/download/v0.4.5/CoreSubtitle.dmg)

For Apple silicon Macs (M1 or later), macOS 14 or later · by [Tech Reality](https://tech-reality.co.uk)

Keep a copy of any file that matters, and please [tell us](mailto:support@tech-reality.co.uk?subject=CoreSubtitle) about anything that goes wrong.

![CoreSubtitle with a list of subtitles, the video beside it, and the waveform below. The video is a made-up example.](assets/app-video.png)

## What it does

- **Edit** the words and times of every subtitle, with undo for each change.
- **Search and replace** across the whole file.
- **Shift times** earlier or later, for all subtitles or just some.
- **Stretch times** when subtitles start in time but drift apart by the end.
- **Open and save .srt and .vtt,** and change one into the other.
- **Unsaved work comes back** if the app or your Mac stops suddenly.
- **Split, merge, insert, delete and sort.**
- **Warnings** for subtitles that overlap, run backwards, are out of order, have no text or go by too fast to read.
- **Video beside the subtitles,** with the current subtitle shown on the picture and marked in the list as it plays.
- **Waveform** of the sound. Choose a subtitle, then drag it to move it, or drag its edges to change when it starts and ends. Drag the red line to move through the sound without changing anything.
- **Notes, styles and regions in a .vtt file are kept** as you edit it and save it as .vtt.
- **Your file stays yours.** Nothing is written to it until you save, and its text encoding and line endings are kept.

## How to use it

The [User Guide](https://github.com/tech-reality/CoreSubtitle-releases/releases/download/v0.4.5/CoreSubtitle-User-Guide.pdf) takes you through it step by step, with pictures. It is also in the download and in the app, under Help. In short:

1. Drag a copy of your .srt or .vtt file onto the window.
2. Click a subtitle, then change its words or times at the bottom.
3. To see and hear it, drag the video onto the same window.
4. Press Cmd+S to save.

## Install

1. [Download `CoreSubtitle.dmg`](https://github.com/tech-reality/CoreSubtitle-releases/releases/download/v0.4.5/CoreSubtitle.dmg), open it, and drag CoreSubtitle onto Applications.
2. In Applications, double-click CoreSubtitle. macOS stops it the first time, because it has not been through Apple's paid notarisation.
   - **macOS 15 and later:** click **Done**, not Move to Bin.
   - **macOS 14:** click **OK**.
3. Open **System Settings › Privacy & Security**, scroll down to Security and click **Open Anyway**. macOS asks once more.
   - **macOS 15 and later:** click **Open Anyway**, then enter your password or use Touch ID.
   - **macOS 14:** click **Open**.

You approve each version once. If there is no Open Anyway button, double-click the app again first. Only do this if you downloaded it from this page, and please don't turn off Gatekeeper.

To check the download is untouched, compare `shasum -a 256 CoreSubtitle.dmg` with [the checksum file](https://github.com/tech-reality/CoreSubtitle-releases/releases/download/v0.4.5/CoreSubtitle.dmg.sha256.txt).

## Privacy

Your subtitles and videos stay on your Mac. CoreSubtitle goes online only when you choose Check for Updates, which asks GitHub for the latest version number and sends nothing about you or your files. The Help menu can open this page or our Buy Me a Coffee page in your browser, or start an email, and the About window links to Buy Me a Coffee. Each happens only when you choose it.

While you have unsaved changes, a spare copy is kept in your own Library folder on this Mac. It is normally removed when you save or close the file. If the app or your Mac stops suddenly, the copy stays, and CoreSubtitle offers it back until you bring it back or delete it. When you bring it back, the old copy is removed only once a new one has been written or you have saved the work to a file. If a new copy cannot be written, for example because the disk is full, the old one stays even if you close without saving, so that your work is not lost.

## Limits

- It reads and writes .srt and .vtt files. Other kinds, such as .ass, are not supported.
- Video and sound use the formats built into macOS, such as MP4, MOV, M4V, MP3, M4A and WAV. MKV and WebM files, and many AVI files, need converting to MP4 first.
- It does not make subtitles from speech or translate them.
- There is no Intel, Windows or Linux version.

## Licence and help

Free to use, but not open source: please share this page rather than the file. [Licence](https://github.com/tech-reality/CoreSubtitle-releases/releases/download/v0.4.5/CoreSubtitle-Licence.txt) · Help: support@tech-reality.co.uk

This repository holds only the downloads. The source code is kept privately.
