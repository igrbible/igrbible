## Ruach Studio · the YuE2 Studio

Songs from words, on your own machine, and a room for the spoken word beside them. On Linux first; on Windows natively and on a Mac, as a beta.

[The Studio](https://github.com/igrbible/Ruach_Studio) · [The Wiki](https://github.com/igrbible/Ruach_Studio/wiki) · [The visiting card](https://ruachstudio.art) · [Latest release: 2.2.0](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.2.0) · [Our model, the 4.6B v2](https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B_v2) · [How it was grown](https://ftw.ruachstudio.art)

[Awesome YUE2](https://github.com/igrbible/Awesome-YUE2): our curated list of everything the YuE2 community has made.

### New in 2.2.0: YuE2-RS-FTW-4.6B v2 and the 256 chain

Out on 15 December 2026.

- **YuE2-RS-FTW-4.6B v2 is the default model**: trained further and chosen by ear over 1,058 probe songs, in [its own repository](https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B_v2) under CC BY-NC-SA 4.0. An update from 2.1.x replaces v1 with v2 at every quant you have; v1 stays on [Hugging Face](https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B) as it was.
- **The 256 chain decodes every new take on an NVIDIA card**: U1 lifts YuE2's latent from 64 to 256 channels, D256 decodes it to 48 kHz stereo, with about 2.3 times fewer dips in the mids. The files are in [goldhub/YuE2-VAE-RS-x3](https://huggingface.co/goldhub/YuE2-VAE-RS-x3).
- **Heun at 64 steps** is the default sampler of the sound half; x3 v3.1 and v3.2 join «Our decoders».
- **Try it in the browser first**: [the Studio on Hugging Face Spaces](https://huggingface.co/spaces/goldhub/YuE2-RS-FTW-4.6B-Studio), and [the Ring](https://huggingface.co/spaces/goldhub/YuE2-RS-FTW-4.6B-Ring): twenty songs in twenty languages and styles, two takes each by v2.

[The release](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.2.0) · [CHANGELOG](https://github.com/igrbible/Ruach_Studio/blob/main/CHANGELOG.md)

### 2.1.2: your own LoRA on our 4.6B, and an equalizer in the player

Out on 7 December 2026.

- **Train your own LoRA on YuE2-RS-FTW-4.6B**, the Studio's default model ([#29](https://github.com/igrbible/Ruach_Studio/issues/29)). The Trainer asks which base to train on and fetches the 4.6B's trainer file from Engine → Models. An adapter made for the 28-layer 3B is flagged and muted on the 38-layer model, with the reason.
- **An equalizer in the player and the compare window**: 30 bands, presets that say what they do, linked faders, and 0 dB that stays at 0 dB. It is played by the browser's own player, and is bypassed by default.
- **Opus 192** for a slow line, the Narrator's moods, a torn intro filled at a click, and 2.1.1's fix for the RTX 50 series.

[The release](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.1.2)

### 2.1.0: a model of our own, the default

Out on 3 December 2026. Every song the Studio sang until now came from m-a-p's YuE2-3B or a fine-tune of it; 2.1.0 sings on a model we grew ourselves.

- **YuE2-RS-FTW-4.6B (v1, Early Preview) is the default.** YuE2-3B grown by us in depth from 28 to 38 layers and trained further on music, with our YuE2-VAE-RS x3 v1 decoding every new take. It runs on your own card, Q8_0 from 7 GB and Q6_K from 4.5 GB; the processor and smaller cards keep m-a-p's YuE2-3B Q5_K_M, by design. v1 is an early preview: the weights will be updated in v2.
- **Open weights.** BF16 and GGUF at BF16, Q8_0 and Q6_K on [Hugging Face](https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B), under CC BY-NC-SA 4.0. The Studio's code stays AGPL.
- **Hear it before you install.** [ftw.ruachstudio.art](https://ftw.ruachstudio.art) tells how it was grown, and [the Ring Space](https://huggingface.co/spaces/goldhub/YuE2-RS-FTW-4.6B-Ring) puts its takes of twenty public cards beside other generators' takes of the same cards.
- **The DAW, a tool of its own**: a project from nothing, your own MIDI files as lanes, the Refiner's steps as a chain on a lane, a bus or the master.
- **Songs fit the card again**: the music's cache is sized to the song, so a long song beside the 4.6B takes 6.3 GB of it instead of 10.9.

Before it, 2.1.0-rc3 brought the Studio to Windows natively: [its article](https://github.com/igrbible/Ruach_Studio/discussions/18).

The whole story: [Ruach Studio 2.1.0 in Discussions](https://github.com/igrbible/Ruach_Studio/discussions/25) · [the downloads](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.1.0) · [the Studio's card](https://ruachstudio.art).

### Tip of the day: which decoder for what

On 9 December 2026 two more releases of our decoder went up on Hugging Face, **YuE2-VAE-RS x3_v3.1** and **x3_v3.2**: x3_v1 trained further for cleaner highs, float32 only, with their measures and costs on [the card](https://huggingface.co/goldhub/YuE2-RS-Finetunes). Which decoder for what:

- **On an NVIDIA card, the 256 chain** (2.2.0's default for every new take): it hums like x3 v1 and v2 and leaves far fewer holes in the mids; its output is unclipped float, so leave about −1 dB of headroom if you master.
- **With YuE2-RS-FTW-4.6B on the processor, RS x3 v2**: gentler and less harsh in the highs. In the Musician choose the decoder (*VAE*) **RS x3 v2**; a take you already have decodes again from its own latents in seconds.
- **With the RS-TW and RS-FW fine-tunes of the 3B, RS x3 v1**, the Studio's default.
- **x3_v3.1**: v1 with cleaner highs at almost no cost in fidelity (SI-SDR 7.82 dB against v1's 7.85); it passed every guard of its training.
- **x3_v3.2**: cleaner highs still, paid for in waveform fidelity (SI-SDR 6.39 dB) and with one guard failed; chosen by ear. To our ears both v3 releases clean up some of a live or worn recording's junk, with a little more squeak at the top.

Ruach Studio 2.2.0 fetches them all (Engine → Models → *Our decoders*). In ComfyUI and PyTorch they work today with [the kit](https://huggingface.co/goldhub/YuE2-RS-Finetunes/tree/main/VAE-RS/kit): in ComfyUI through its node pack `comfyui-yue2-vae-rs` (*YuE2 VAE-RS Loader* and *YuE2 VAE-RS Decode*); `comfyui-native.patch` is for building the decoder into ComfyUI itself, since unpatched ComfyUI silently drops the 210 tensors of the new units from a checkpoint that bundles it.
