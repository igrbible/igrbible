## Ruach Studio · the YuE2 Studio

Songs from words, on your own machine, and a room for the spoken word beside them. On Linux first; on Windows natively and on a Mac, as a beta.

[The Studio](https://github.com/igrbible/Ruach_Studio) · [The Wiki](https://github.com/igrbible/Ruach_Studio/wiki) · [The visiting card](https://ruachstudio.art) · [Latest release: 2.2.1](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.2.1) · [Our model, the 4.6B v2](https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B_v2) · [How it was grown](https://ftw.ruachstudio.art)

[Awesome YUE2](https://github.com/igrbible/Awesome-YUE2): our curated list of everything the YuE2 community has made.

### New in 2.2.1: a version B of every take, designed words on the film

Out on 20 December 2026.

- **Auto-EQ**: a switch under the Style, off by default, makes an equalized version B of each new take beside the untouched A, its preset picked by the style.
- **The Videographer's designed words**: five looks for the title card, the sung line, the lower third, the section's marker and the end card; the sung word lights up by its own time; Hebrew runs right to left.
- **A Studio that stays up**: a full graphics card, or a song too long for the engine's cache, fails that one song with its reason, and the queue goes on.
- **Windows 11 and the Mac (beta)**: the Windows zip is the very build of our Windows 11 soak; the Mac package for Apple Silicon is back as a beta ([#41](https://github.com/igrbible/Ruach_Studio/issues/41)).

[The release](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.2.1) · [CHANGELOG](https://github.com/igrbible/Ruach_Studio/blob/main/CHANGELOG.md)

### 2.2.0: YuE2-RS-FTW-4.6B v2 and the 256 chain

Out on 15 December 2026.

- **YuE2-RS-FTW-4.6B v2 is the default model**: trained further and chosen by ear over 1,058 probe songs, in [its own repository](https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B_v2) under CC BY-NC-SA 4.0. An update from 2.1.x replaces v1 with v2 at every quant you have; v1 stays on [Hugging Face](https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B) as it was.
- **The 256 chain decodes every new take on an NVIDIA card**: U1 lifts YuE2's latent from 64 to 256 channels, D256 decodes it to 48 kHz stereo, with about 2.3 times fewer dips in the mids. The files are in [goldhub/YuE2-VAE-RS-x3](https://huggingface.co/goldhub/YuE2-VAE-RS-x3).
- **Heun at 64 steps** is the default sampler of the sound half; x3 v3.1 and v3.2 join «Our decoders».
- **Try it in the browser first**: [the Studio on Hugging Face Spaces](https://huggingface.co/spaces/goldhub/YuE2-RS-FTW-4.6B-Studio), and [the Ring](https://huggingface.co/spaces/goldhub/YuE2-RS-FTW-4.6B-Ring): twenty songs in twenty languages and styles, two takes each by v2.

[The release](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.2.0) · [CHANGELOG](https://github.com/igrbible/Ruach_Studio/blob/main/CHANGELOG.md)

Earlier releases, 2.1.2 (your own LoRA on our 4.6B, an equalizer in the player) and 2.1.0 (our own model, the default) among them: [all releases](https://github.com/igrbible/Ruach_Studio/releases).

### Tip of the week: let Auto-EQ make a version B

In the Musician, under the Style, turn on **Auto-EQ on denoise**. Each new take then comes with a second, equalized version under the same card, behind its **EQ** button; version A stays the take as it was sung, untouched. The preset follows the word your style ends on, so *christian rock*, *industrial metal* and *jazz ballad* each get their own curve.

For a take you already have, open its menu and choose **EQ Transformation Preview…**: hear every preset on that take and keep the one you like as its version B. The Refiner's **Equalizer** step has the same presets for a stem or a mix.

### Our recommendations

- **An NVIDIA card with 8 GB or more**: YuE2-RS-FTW-4.6B v2 at Q8_0 (from 7 GB), the default Heun at 64 steps, and the 256 chain for every new take (Engine → Models → «Our decoders»). The chain's output is unclipped float: leave about −1 dB of headroom if you master.
- **A smaller card or the processor**: m-a-p's YuE2-3B Q5_K_M, the Studio's choice there by design. On a CPU, pick *Multistep · AB2* under *Sampling and Denoising → Solver*: Heun 64 makes two model calls a step, and a 30 s song can take an hour.
- **The 4.6B on the processor**: decode with RS x3 v2, gentler in the highs.
- **Your own voice or style**: train a LoRA on the 4.6B in the Trainer (Linux), and keep its weight low, so it colours the song without drowning the words.
- **Compare by ear**: put two to four takes of one song side by side in the compare window; one listen on good headphones tells more than any single number.
