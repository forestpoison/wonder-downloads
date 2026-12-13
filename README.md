<div align="center">

<img src="images/ribbon.png" alt="" width="76">

# Wonder

**Audio to MIDI for Windows**

Capture a passage from an app, correct the notes and drag the performance into your DAW.

[**Download Wonder 1.0 RC3 · Windows x64 · 390 MiB**](https://github.com/forestpoison/wonder-downloads/releases/download/v1.0.0-rc.3/Wonder-1.0.0-rc.3-Setup-x64.exe)

[Release notes](https://github.com/forestpoison/wonder-downloads/releases/tag/v1.0.0-rc.3) · [SHA-256](https://github.com/forestpoison/wonder-downloads/releases/download/v1.0.0-rc.3/SHA256.txt) · [Engine guide](GUIDE.md) · [Personal-use license](LICENSE.txt)

</div>

![Wonder in Graphite showing an accelerating C, Am, F and G progression, a chord staff and the detected tempo curve](images/roll.png)

## Try the take above

1. Download the [18-second audio clip](https://github.com/forestpoison/wonder-downloads/releases/download/v1.0.0-rc.3/Wonder-Chords.wav) and drop it onto the piano roll. This example uses synthesized notes and gradually speeds up.
2. Select **Live piano** to follow the notes, or **Piano** to analyze the whole passage. Switch between **Original** and **MIDI** to hear what the transcription picked up.
3. Compare it with the [MIDI from the live pass](https://github.com/forestpoison/wonder-downloads/releases/download/v1.0.0-rc.3/Wonder-Chords.mid). Listen for short bass notes and repeated attacks. Turn on **Edit notes** to adjust the pitch, duration or velocity before dragging MIDI into your DAW.

## Find a part in a mix

Choose **Goal** to pick an instrument and leave **Engine** on **Auto** for a first pass. Try **Full mix** for multiple parts. Open **Tracks** to hear a part on its own or combine tracks. Transcription is approximate, especially when instruments overlap.

Press **V** to switch between the piano roll and falling notes. **Ctrl+T** opens the playable keyboard and live chord display.

![The same take shown as falling notes in the Porcelain theme](images/falling.png)

## Install and update

- Use the **Setup-x64.exe** release asset on Windows 10 build 19041 or newer, x64. The installer includes .NET Desktop. It is unsigned. Check its SHA-256 against the release checksum before running it.
- Piano, tempo and small multi-instrument models work offline. MuScriptor needs AVX2/FMA and the Vulkan loader from your GPU driver.
- To add more models, open **Settings → Engine manager**. Optional downloads require internet access. Allow at least 30 GB free for the full set and caches.
- Back up important takes with **Ctrl+Shift+S** before updating. For new versions, use **Watch → Custom → Releases** on this repository.

Wonder is free for personal, non-commercial use. Use audio you have the right to transcribe. [Third-party terms](GUIDE.md#included-engines) apply separately. Your audio is processed locally. **History** can retain original recordings on your computer.

This repository contains the download guide and previews. GitHub’s automatic source archives contain these materials only. The Wonder application source is private.
