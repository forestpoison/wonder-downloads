# Wonder for Windows

Turn an audio clip into MIDI you can edit. Record an app with **Record** and **Stop** or drop a WAV or MP3 onto the piano roll. Pick **Goal** to choose the part you want. Leave **Engine** on Auto for a first pass. Press **Reanalyze** to try another model.

Switch between **Original** and **MIDI** to listen. Open **Tracks** to pick a part, use **Edit notes** to correct notes and velocity, then drag **Drag MIDI** into your DAW. **History** stores local takes in `%LOCALAPPDATA%\wonder\History`. Use **Ctrl+Shift+S** to save a portable project.

## Included engines

- **Piano** · [Online AMT](https://github.com/jdasam/online_amt) by Dasaem Jeong. The [streaming ONNX conversion by fschuh](https://github.com/fschuh/piano-transcription-engine/tree/9b61d159a320109a5bbe508ac4fd9b6e1679dfd6/assets/models) uses the pretrained piano checkpoint. MIT license.
- **Tempo** · [Beat This!](https://github.com/CPJKU/beat_this) by Francesco Foscarin, Jan Schlüter and Gerhard Widmer. [ONNX conversion by nilsbc](https://huggingface.co/nilsbc/beat-this-onnx) of final0 and logmel. MIT license.
- **Multiple instruments** · [MuScriptor](https://github.com/muscriptor/muscriptor) Small by Mirelo and Kyutai, [converted to float16 GGUF by DamRsn](https://huggingface.co/DamRsn/muscriptor-gguf) and used without further changes. The model weights are under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Use only music you have the right to transcribe. See `licenses/MuScriptorNotice.txt` for the upstream conditions. The [native inference code](https://github.com/DamRsn/muscriptor.cpp) is MIT licensed. Requires AVX2/FMA and a graphics driver with the Vulkan loader.

## Optional engines

Open **Settings → Engine manager**. Choose **Install** for a package or **Install all** for the complete set. Downloads require internet access and depend on third-party hosts. Allow at least 30 GB free for a full install and caches. **Verify installed** checks your installation.

Optional downloads have separate terms. Check each project's license and the terms for its weights before use. A code license may not cover model weights.

- [MuScriptor Medium and Large](https://huggingface.co/DamRsn/muscriptor-gguf) follow the same weight terms as Small.
- [Basic Pitch](https://github.com/spotify/basic-pitch) for pitched instruments, [ADTOF](https://github.com/MZehren/ADTOF) for drums (CC BY-NC-SA 4.0) and [Demucs](https://github.com/facebookresearch/demucs) for stem separation.
- [Piano transcription inference](https://github.com/qiuqiangkong/piano_transcription_inference) with its [separate piano checkpoint](https://zenodo.org/records/4034264).
- [ROSVOT and RMVPE](https://github.com/RickyL-2000/ROSVOT) for singing and melody. Check upstream checkpoint terms separately.

## Privacy and credits

Wonder processes audio on your computer. Recording can include sound from other apps or browser tabs. Local history can include original audio. Uninstalling Wonder leaves this history on disk. Optional downloads contact external hosts. Microsoft DirectML may collect usage information under the [Microsoft privacy statement](https://privacy.microsoft.com/privacystatement).

See the installed licenses directory for individual terms, including .NET, DirectML, ONNX Runtime, NAudio, ggml, pffft, Bravura, Inter, IBM Plex Mono, DM Serif Display and Lucide. The installer uses [Inno Setup](https://jrsoftware.org/isinfo.php). The optional sample reader follows [NCW format notes](https://github.com/monomadic/ncw/blob/main/FORMAT.md). No third-party piano sample bank is included.

[Updates and release notes](https://github.com/forestpoison/wonder-downloads/releases)
