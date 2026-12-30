## Ruach Studio · the YuE2 Studio

Songs from words, on your own machine, and a room for the spoken word beside them. On Linux first; on Windows natively, as a beta; on a Mac as an experiment.

[The Studio](https://github.com/igrbible/Ruach_Studio) · [The Wiki](https://github.com/igrbible/Ruach_Studio/wiki) · [The visiting card](https://ruachstudio.art) · [Latest release: 2.2.3](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.2.3) · [Our model, the 4.6B v2](https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B_v2) · [How it was grown](https://ftw.ruachstudio.art)

Between 2 and 26 December 2026 our 4.6B, v1 and v2 together, was downloaded from Hugging Face more than 140,000 times, and ComfyUI (from 0.48.0, by our [pull request #18125](https://github.com/Comfy-Org/ComfyUI/pull/18125)), audio.cpp and other studios run it too. Next: [FTW 6.3B](https://huggingface.co/goldhub/YuE2-RS-FTW-6.3B), planned for 6 February 2027.

[Awesome YUE2](https://github.com/igrbible/Awesome-YUE2): our curated list of everything the YuE2 community has made.

**📻 Our own radio is on the air: [radio.ruachstudio.art](https://radio.ruachstudio.art/).** Our songs on one channel, the probes of FTW 4.6B on the other, with and without words, all made with the Studio and sent out from our home by the Broadcaster. Under every song stand its model, decoder and sampler.

**Support.** The Studio and its models stay free, whether one gives or not; [a gift](https://buy.stripe.com/cNi4gz39t2R77bT6ey67S02) becomes GPU hours and new models, and it is no payment for the weights and no licence to them.

### New in 2.2.3: a radio of your own, a reel of the chorus, stems that hear right

Out on 28 December 2026.

- **The Broadcaster (experimental)**: your marked songs play day and night on up to eight channels, for you, for your home or for the world, on a page of their own and in any radio player. It needs no graphics card and no other program.
- **The Videographer**: *Reel* cuts the song's strongest part into an upright film with its words, in one press; *Film it for me* asks four questions and makes a first draft of a clip.
- **Stems are cleaner**: the models that split a song are given the rate they learned at.
- **Analog Gateway (experimental)**: a take goes out through your own compressor or preamp and comes back lined up to the sample. [What an ART Pro VLA III does](https://github.com/igrbible/Ruach_Studio/blob/main/docs/VLA-III-GOLD-LION.md), measured.
- **The Guided Tour (experimental)**: a voice walks with you through every room, in English and Russian.
- **AMD and Intel**: an Intel Arc sings faster; for AMD there are new paths behind a switch: on PrEzi3's Radeon RX 7900 XTX a song at BF16 took 296 s in place of 545. If you have another Radeon, [give us a few minutes of it](https://github.com/igrbible/Ruach_Studio/issues/19).

[The release](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.2.3) · [CHANGELOG](https://github.com/igrbible/Ruach_Studio/blob/main/CHANGELOG.md)

### 2.2.0: YuE2-RS-FTW-4.6B v2 and the 256 chain

Out on 15 December 2026.

- **YuE2-RS-FTW-4.6B v2 is the default model**: trained further and chosen by ear over 1,058 probe songs, in [its own repository](https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B_v2) under CC BY-NC-SA 4.0. An update from 2.1.x replaces v1 with v2 at every quant you have; v1 stays on [Hugging Face](https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B) as it was.
- **The 256 chain decodes every new take on an NVIDIA card**: U1 lifts YuE2's latent from 64 to 256 channels, D256 decodes it to 48 kHz stereo, with about 2.3 times fewer dips in the mids. The files are in [goldhub/YuE2-VAE-RS-x3](https://huggingface.co/goldhub/YuE2-VAE-RS-x3).
- **Heun at 64 steps** is the default sampler of the sound half; x3 v3.1 and v3.2 join «Our decoders».
- **Try it in the browser first**: [the Studio on Hugging Face Spaces](https://huggingface.co/spaces/goldhub/YuE2-RS-FTW-4.6B-Studio), and [the Ring](https://huggingface.co/spaces/goldhub/YuE2-RS-FTW-4.6B-Ring): twenty songs, twenty styles in nine languages, two takes each by v2.

[The release](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.2.0) · [CHANGELOG](https://github.com/igrbible/Ruach_Studio/blob/main/CHANGELOG.md)

Earlier releases, [2.2.2](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.2.2) (songs brought back from an old folder, a score changed by words, the Trainer in far less of the card), [2.2.1](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.2.1) (Auto-EQ, designed words on the film), 2.1.2 (your own LoRA on our 4.6B, an equalizer in the player) and 2.1.0 (our own model, the default) among them: [all releases](https://github.com/igrbible/Ruach_Studio/releases).

### Tip of the week: put your songs on the air

Switch the Broadcaster on in **Engine → Defaults → Radio** and its room appears in the bar. Give a channel a name, put a song on it with the headphones on its card in the Librarian, and press the switch: in half a minute the first song sounds. Open the listeners' page in another tab and listen; [ours](https://radio.ruachstudio.art/) shows what it can sound like. New songs come round oftener at first, and none returns too soon.

### Our recommendations

- **An NVIDIA card with 8 GB or more**: YuE2-RS-FTW-4.6B v2 at Q8_0 (from 7 GB), the default Heun at 64 steps, and the 256 chain for every new take (Engine → Models → «Our decoders»). The chain's output is unclipped float: leave about −1 dB of headroom if you master.
- **A smaller card or the processor**: m-a-p's YuE2-3B Q5_K_M, the Studio's choice there by design. On a CPU, pick *Multistep · AB2* under *Sampling and Denoising → Solver*: Heun 64 makes two model calls a step, and a 30 s song can take an hour.
- **The 4.6B on the processor**: decode with RS x3 v2, gentler in the highs.
- **Your own voice or style**: train a LoRA on the 4.6B in the Trainer (Linux), and keep its weight low, so it colours the song without drowning the words.
- **Compare by ear**: put two to four takes of one song side by side in the compare window; one listen on good headphones tells more than any single number.
