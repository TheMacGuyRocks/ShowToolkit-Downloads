# ShowToolkit downloads

Apps from [ShowToolkit](https://showtoolkit.co.uk) that you install yourself. Files are on the [Releases](../../releases) page.

## CueFeed (Mac)

Shows what QLab is playing, and what is coming next, as a video stream for an Eos magic sheet.
[About CueFeed](https://showtoolkit.co.uk/cuefeed)

Needs a Mac (Apple Silicon or Intel), QLab, and Eos 3.3.5 or later.

1. Download the `.dmg` from [Releases](../../releases), open it and drag CueFeed to Applications.
2. The app isn't signed with an Apple Developer ID, so run this once in Terminal:

   ```bash
   xattr -dr com.apple.quarantine /Applications/CueFeed.app
   ```

3. Open CueFeed. Allow Local Network access, and incoming connections if the firewall asks.

CueFeed includes FFmpeg 9.1 with x264 as a separate program, under the GNU GPL version 3 or later.
[FFmpeg source](https://ffmpeg.org/releases/ffmpeg-9.1.tar.xz) ·
[build scripts](https://git.martin-riedl.de/ffmpeg/build-script) ·
[builds](https://ffmpeg.martin-riedl.de)

## EW-DX Dashboard (Windows)

Download it from [its page](https://showtoolkit.co.uk/ewdx).

---

Not affiliated with or endorsed by Figure 53, ETC or Sennheiser. QLab, Eos and EW-DX are trademarks of their owners.
