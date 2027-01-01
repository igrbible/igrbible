## Ruach Studio · the YuE2 Studio

Songs from words, on your own machine, and a room for the spoken word beside them. On Linux first; on Windows natively, as a beta; on a Mac as an experiment.

[The Studio](https://github.com/igrbible/Ruach_Studio) · [The Wiki](https://github.com/igrbible/Ruach_Studio/wiki) · [The visiting card](https://ruachstudio.art) · [Latest release: 2.2.4](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.2.4) · [Our model, the 4.6B v2](https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B_v2) · [How it was grown](https://ftw.ruachstudio.art)

Between 2 and 26 December 2026 our 4.6B, v1 and v2 together, was downloaded from Hugging Face more than 140,000 times, and ComfyUI (from 0.48.0, by our [pull request #18125](https://github.com/Comfy-Org/ComfyUI/pull/18125)), audio.cpp and other studios run it too. Next: [Ruach FTW-6.3B](https://huggingface.co/goldhub/Ruach-FTW-6.3B), planned for 6 February 2027.

[Awesome YUE2](https://github.com/igrbible/Awesome-YUE2): our curated list of everything the YuE2 community has made.

**📻 Our own radio is on the air: [radio.ruachstudio.art](https://radio.ruachstudio.art/).** Our songs on one channel, the probes of FTW 4.6B on the other, with and without words, all made with the Studio and sent out from our home by the Broadcaster. Under every song stand its model, decoder and sampler.

**Support.** The Studio and its models stay free, whether one gives or not; [a gift](https://buy.stripe.com/cNi4gz39t2R77bT6ey67S02) becomes GPU hours and new models, and it is no payment for the weights and no licence to them.

### New in 2.2.4: new installs work again, and an easier beginning

Out on 1 January 2027.

- **New installs work again, on Windows and on a Mac.** If yours stopped at «exit 3», unpack 2.2.4 over the folder and start it: it goes on.
- **The first start in two buttons**, the engine's start told step by step, and one line that names the model for your card.
- **Instrumental, one card with three buttons**: the voice's melody on an instrument, the band alone for you to sing over, or a song you have, arranged anew without a voice.
- **Your own stems** come in from your DAW or another program, with no graphics card needed.
- **RS x3 v2 decodes the songs again, on every card**; the 256 chain stays a choice.
- **The Broadcaster (experimental)**: a listeners' page worth sending to friends, and a host between the songs if you want one.
- **The Guided Tour speaks seven languages**, and the Narrator has thirteen more voices.
- **AMD**: with the new paths on, a song at BF16 took 296 s in place of 545 on SoniC's Radeon RX 7900 XTX. If you have another Radeon, [give us a few minutes of it](https://github.com/igrbible/Ruach_Studio/issues/19).

[The release](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.2.4) · [CHANGELOG](https://github.com/igrbible/Ruach_Studio/blob/main/CHANGELOG.md) · [The first evening: from the download to the first song](https://github.com/igrbible/Ruach_Studio/wiki/The-first-evening)

### 2.2.0: YuE2-RS-FTW-4.6B v2 and the 256 chain

Out on 15 December 2026.

- **YuE2-RS-FTW-4.6B v2 is the default model**: trained further and chosen by ear over 1,058 probe songs, in [its own repository](https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B_v2) under CC BY-NC-SA 4.0. An update from 2.1.x replaces v1 with v2 at every quant you have; v1 stays on [Hugging Face](https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B) as it was.
- **The 256 chain**, a second decoder for an NVIDIA card (the default there until 2.2.3): U1 lifts YuE2's latent from 64 to 256 channels, D256 decodes it to 48 kHz stereo, with about 2.3 times fewer dips in the mids. The files are in [goldhub/YuE2-VAE-RS-x3](https://huggingface.co/goldhub/YuE2-VAE-RS-x3).
- **Heun at 64 steps** is the default sampler of the sound half; x3 v3.1 and v3.2 join «Our decoders».
- **Try it in the browser first**: [the Studio on Hugging Face Spaces](https://huggingface.co/spaces/goldhub/YuE2-RS-FTW-4.6B-Studio), and [the Ring](https://huggingface.co/spaces/goldhub/YuE2-RS-FTW-4.6B-Ring): forty songs in fourteen languages, two takes each by v2.

[The release](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.2.0) · [CHANGELOG](https://github.com/igrbible/Ruach_Studio/blob/main/CHANGELOG.md)

Earlier releases, [2.2.3](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.2.3) (a radio of your own, a reel of the chorus, cleaner stems), [2.2.2](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.2.2) (songs brought back from an old folder, a score changed by words, the Trainer in far less of the card), [2.2.1](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.2.1) (Auto-EQ, designed words on the film), 2.1.2 (your own LoRA on our 4.6B, an equalizer in the player) and 2.1.0 (our own model, the default) among them: [all releases](https://github.com/igrbible/Ruach_Studio/releases).

### Tip of the week: an instrumental, three ways

In the Musician, **Setup → Plan**, open the card **Instrumental**. *Melody to an instrument* gives the voice's tune to an instrument. *Room for a voice* sings one score three times, and its third take, the **Minus**, is the band alone, for you to sing over. *New arrangement, no voice* plays a song you have in another style. Name one genre and three or four instruments, never what you do not want. Which button when, and what to do if the model sings all the same: [the article](https://github.com/igrbible/Ruach_Studio/wiki/An-instrumental-three-ways).

### Our recommendations

- **An NVIDIA card with 8 GB or more**: YuE2-RS-FTW-4.6B v2 at Q8_0 (from 7 GB), the default Heun at 64 steps, and the default decoder, RS x3 v2. If you like the middle forward, try the 256 chain (Engine → Models → «Our decoders»); its output is unclipped float, so leave about −1 dB of headroom if you master.
- **A smaller card or the processor**: m-a-p's YuE2-3B Q5_K_M, the Studio's choice there by design. On a CPU, pick *Multistep · AB2* under *Sampling and Denoising → Solver*: Heun 64 makes two model calls a step, and a 30 s song can take an hour.
- **Your own voice or style**: train a LoRA on the 4.6B in the Trainer (Linux), and keep its weight low, so it colours the song without drowning the words.
- **Compare by ear**: put two to four takes of one song side by side in the compare window; one listen on good headphones tells more than any single number.
