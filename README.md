# Separating the voice from the music

Two ways of splitting a song into voice and instruments, side by side in a small desktop application:

1. **Signal processing**: a filter that keeps or removes frequencies on the spectrogram.
2. **Deep learning**: a U-Net trained on 128 × 128 pieces of spectrogram (TensorFlow / Keras).

**Skills shown:** Python, Fourier transform, spectrograms, convolutional networks, team work.

| File | Content |
|---|---|
| `traitementFiltre.py` | Frequency filter |
| `traitementApprentissage.py` | U-Net |
| `unet_model_vocals.keras` | Trained model for the voice |
| `affichage_spectrogramme.py` | Spectrogram display |
| `Interface musique.py` | Application window |
| `*.wav` | Sound examples |

Team project of seven students at CY Tech, 2024-2025: Benjamin Lorion, Martin Pointeau, Rayane Seddiki, Nathan Wohl,
Tobias Koniarz, Robin Khatib, Oscar Medrano.
