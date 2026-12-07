## Ruach Studio · the YuE2 Studio

Songs from words, on your own machine, and a room for the spoken word beside them. On Linux first; on Windows natively and on a Mac, as a beta.

[The Studio](https://github.com/igrbible/Ruach_Studio) · [The Wiki](https://github.com/igrbible/Ruach_Studio/wiki) · [The visiting card](https://ruachstudio.art) · [Latest release: 2.1.2](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.1.2) · [Our model, the 4.6B](https://ftw.ruachstudio.art)

[Awesome YUE2](https://github.com/igrbible/Awesome-YUE2): our curated list of everything the YuE2 community has made.

### New in 2.1.2: your own LoRA on our 4.6B, and an equalizer in the player

Out on 7 December 2026.

- **Train your own LoRA on YuE2-RS-FTW-4.6B**, the Studio's default model ([#29](https://github.com/igrbible/Ruach_Studio/issues/29)). The Trainer asks which base to train on and fetches the 4.6B's trainer file from Engine → Models. An adapter made for the 28-layer 3B is flagged and muted on the 38-layer model, with the reason.
- **An equalizer in the player and the compare window**: 30 bands, presets that say what they do, linked faders, and 0 dB that stays at 0 dB. It is played by the browser's own player, and is bypassed by default.
- **Opus 192** for a slow line, the Narrator's moods, a torn intro filled at a click, and 2.1.1's fix for the RTX 50 series.

[The release](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.1.2) · [CHANGELOG](https://github.com/igrbible/Ruach_Studio/blob/main/CHANGELOG.md)

### 2.1.0: a model of our own, the default

Out on 3 December 2026. Every song the Studio sang until now came from m-a-p's YuE2-3B or a fine-tune of it; 2.1.0 sings on a model we grew ourselves.

- **YuE2-RS-FTW-4.6B (v1, Early Preview) is the default.** YuE2-3B grown by us in depth from 28 to 38 layers and trained further on music, with our YuE2-VAE-RS x3 v1 decoding every new take. It runs on your own card, Q8_0 from 7 GB and Q6_K from 4.5 GB; the processor and smaller cards keep m-a-p's YuE2-3B Q5_K_M, by design. v1 is an early preview: the weights will be updated in v2.
- **Open weights.** BF16 and GGUF at BF16, Q8_0 and Q6_K on [Hugging Face](https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B), under CC BY-NC-SA 4.0. The Studio's code stays AGPL.
- **Hear it before you install.** [ftw.ruachstudio.art](https://ftw.ruachstudio.art) tells how it was grown, and [the Ring Space](https://huggingface.co/spaces/goldhub/YuE2-RS-FTW-4.6B-Ring) puts its takes of twenty public cards beside other generators' takes of the same cards.
- **The DAW, a tool of its own**: a project from nothing, your own MIDI files as lanes, the Refiner's steps as a chain on a lane, a bus or the master.
- **Songs fit the card again**: the music's cache is sized to the song, so a long song beside the 4.6B takes 6.3 GB of it instead of 10.9.

Before it, 2.1.0-rc3 brought the Studio to Windows natively: [its article](https://github.com/igrbible/Ruach_Studio/discussions/18).

The whole story: [Ruach Studio 2.1.0 in Discussions](https://github.com/igrbible/Ruach_Studio/discussions/25) · [the downloads](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.1.0) · [the Studio's card](https://ruachstudio.art).

### Tip of the week: which decoder for which weights

This week we measured why the 4.6B can sound harsh and gritty at the top. On real music our decoder is faithful: RS x3 v1 renders a real track's latents within about half a decibel of the original. The 4.6B's extra brightness, about 4 dB more than real music above 4 kHz and wider in the stereo side, is already in the latents the model writes, and the decoder passes it on. So:

- **With YuE2-RS-FTW-4.6B, decode with RS x3 v2.** Its second branch was trained with a gentler weight on the highs, and with the 4.6B it sounds gentler and less harsh to our ears. In the Musician choose *VAE* → **RS x3 v2**. A take you already have can be decoded again from its own latents in seconds.
- **With the RS-TW and RS-FW fine-tunes of the 3B, keep RS x3 v1**, the Studio's default.
- **If the top still bites**, try the player's equalizer: *De-harsh 6–16 kHz* or the lighter *Tame sand*. The take itself stays untouched.

The real fix belongs in the model, and v2 of the 4.6B weights is on its way.
