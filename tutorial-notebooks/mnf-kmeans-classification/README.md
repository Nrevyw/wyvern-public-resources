# Unsupervised Classification with MNF and k-means

Group the pixels of a Wyvern scene by spectral similarity with no labels, no reference spectra and
no training data, using Lake Maracaibo and its algae blooms as the example.

The notebook walks through:

1. **Why PCA is not enough**: it ranks components by variance, which brightness and noise both
   inflate.
2. **MNF**: estimate the sensor noise from neighbouring pixels, whiten the data by it, and rank the
   components by signal against noise instead, using Spectral Python (SPy).
3. **k-means**: group the pixels using only the components that carry signal.
4. **Naming the groups** by reading their mean spectra, and choosing k.

To follow along with the write up, visit the knowledge centre:
https://knowledge.wyvern.space/docs/tutorials/python/mnf_kmeans_classification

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

**Scene:** Dragonette-003 over Lake Maracaibo, Venezuela, 4 January 2026. The crop catches the edge
of the city next to water carrying a large algae bloom, which gives the clustering several clearly
different surfaces to find.

Questions or ideas? Join the
[GitHub Discussions](https://github.com/Nrevyw/wyvern-public-resources/discussions).
