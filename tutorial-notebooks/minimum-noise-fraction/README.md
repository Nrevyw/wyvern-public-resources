# Minimum Noise Fraction with Python

Separate the real signal in a Wyvern hyperspectral scene from sensor noise with the Minimum Noise
Fraction (MNF) transform, using Lake Maracaibo and its algae blooms as the example.

The notebook walks through:

1. **What PCA ranks first**: it ranks components by variance, which brightness and noise both
   inflate.
2. **Estimating the noise** in each band from neighbouring pixels.
3. **MNF**: whiten the data by the noise and rank the components by signal against noise instead,
   using Spectral Python (SPy).
4. **Comparing with PCA**: see where each method puts the faint algae signal.

To follow along with the write up, visit the knowledge centre:
https://knowledge.wyvern.space/docs/tutorials/python/minimum_noise_fraction

## Running the notebook

The notebook is self contained and installs what it needs with a `%pip install` cell, so there is no
environment to set up.

- **Google Colab (easiest):** open it with the "Open in Colab" badge at the top of the notebook, then
  run the cells top to bottom.
- **Local Jupyter:** open the notebook in JupyterLab or VS Code (Python 3.10 or newer) and run it.

The notebook is committed with its outputs already run, so you can read it through on GitHub without
executing anything. To regenerate them, run it top to bottom; it downloads what it needs itself.

## Data

A Wyvern Dragonette L2A surface reflectance scene from the
[Wyvern Open Data Program](https://opendata.wyvern.space/#/?.language=en). The notebook downloads
the whole scene once, a few gigabytes, into a folder named after it and skips the download on later
runs. It then reads a 1024 by 1024 window from the saved copy. Set `WINDOW = None` to work on the full image instead.

**Scene:** Dragonette-003 over Lake Maracaibo, Venezuela, 4 January 2026. The crop catches the edge
of the city next to water carrying a large algae bloom, which gives a wide range of signal in one
scene.

Questions or ideas? Join the
[GitHub Discussions](https://github.com/Nrevyw/wyvern-public-resources/discussions).
