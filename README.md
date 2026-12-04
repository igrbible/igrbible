## Ruach Studio · the YuE2 Studio

Songs from words, on your own machine, and a room for the spoken word beside them. On Linux first; on Windows natively and on a Mac, as a beta.

[The Studio](https://github.com/igrbible/Ruach_Studio) · [The Wiki](https://github.com/igrbible/Ruach_Studio/wiki) · [The visiting card](https://ruachstudio.art) · [Latest release: 2.1.0](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.1.0) · [Our model, the 4.6B](https://ftw.ruachstudio.art)

[Awesome YUE2](https://github.com/igrbible/Awesome-YUE2): our curated list of everything the YuE2 community has made.

### New in 2.1.0: a model of our own, the default

Out on 3 December 2026. Every song the Studio sang until now came from m-a-p's YuE2-3B or a fine-tune of it; 2.1.0 sings on a model we grew ourselves.

- **YuE2-RS-FTW-4.6B (v1, Early Preview) is the default.** YuE2-3B grown by us in depth from 28 to 38 layers and trained further on music, with our YuE2-VAE-RS x3 v1 decoding every new take. It runs on your own card, Q8_0 from 7 GB and Q6_K from 4.5 GB; the processor and smaller cards keep m-a-p's YuE2-3B Q5_K_M, by design. v1 is an early preview: the weights will be updated in v2.
- **Open weights.** BF16 and GGUF at BF16, Q8_0 and Q6_K on [Hugging Face](https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B), under CC BY-NC-SA 4.0. The Studio's code stays AGPL.
- **Hear it before you install.** [ftw.ruachstudio.art](https://ftw.ruachstudio.art) tells how it was grown, and [the Ring Space](https://huggingface.co/spaces/goldhub/YuE2-RS-FTW-4.6B-Ring) puts its takes of twenty public cards beside other generators' takes of the same cards.
- **The DAW, a tool of its own**: a project from nothing, your own MIDI files as lanes, the Refiner's steps as a chain on a lane, a bus or the master.
- **Songs fit the card again**: the music's cache is sized to the song, so a long song beside the 4.6B takes 6.3 GB of it instead of 10.9.

Before it, 2.1.0-rc3 brought the Studio to Windows natively: [its article](https://github.com/igrbible/Ruach_Studio/discussions/18).

The whole story: [Ruach Studio 2.1.0 in Discussions](https://github.com/igrbible/Ruach_Studio/discussions/25) · [the downloads](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.1.0) · [the Studio's card](https://ruachstudio.art).

### Tip of the week: a stem through an amp

In the Refiner, split a take's stems, open the **Amp (NAM)** step on the guitar or the bass, and pick one of the ten captures that come with the Studio. Leave **Cabinet** on *Auto*, set **Drive** and **Dry/wet** by ear, and the amp's sound lands as a lane of its own in the DAW, with the dry stem untouched. Got a `.nam` of your own? **Add capture…** takes it. Step by step: [Playing a stem through an amp](https://github.com/igrbible/Ruach_Studio/wiki/Playing-a-stem-through-an-amp).
