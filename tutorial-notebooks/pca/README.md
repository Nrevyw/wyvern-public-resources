# Principal Component Analysis with Python

Reduce the 31 bands of a Wyvern Dragonette scene to a handful of components that carry nearly all of
how the scene varies, using irrigated farmland in southern Alberta as the example.

The notebook walks through four steps:

1. **Measure the redundancy**: how closely neighbouring bands repeat each other, which is why PCA
   works at all.
2. **Fit PCA** to every usable pixel, with a fixed sign convention so the figures are reproducible.
3. **Read the components**: explained variance, and the band weights that say what each component is
   contrasting.
4. **Build colour composites** from the components and export them as a GeoTIFF.

To follow along with the write up, visit the knowledge centre:
https://knowledge.wyvern.space/docs/tutorials/python/pca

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
[Wyvern Open Data Program](https://opendata.wyvern.space/#/?.language=en). The notebook reads a
1024 by 1024 window straight out of the Cloud Optimized GeoTIFF over the network, so it never
downloads the whole scene. Set `WINDOW = None` to work on the full image instead.

**Scene:** Dragonette-004 over southern Alberta, 5 October 2025, the same scene as the index calculation tutorial.

Questions or ideas? Join the
[GitHub Discussions](https://github.com/Nrevyw/wyvern-public-resources/discussions).
