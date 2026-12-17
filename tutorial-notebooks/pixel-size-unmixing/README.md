# Pixel size and spectral unmixing with Python

Where two surfaces meet inside a pixel, its spectrum is a blend of both, and the larger the pixel,
the more often that happens. This notebook measures that on centre pivot fields in Al Jawf, Saudi
Arabia.

The notebook walks through:

1. **Endmembers**: three reference spectra taken from the image: green crop, sand and brown field.
2. **Unmixing**: fractions that are at least zero and add up to one, fitted with SciPy's `nnls`.
3. **The fit**: fraction maps with the pixels three endmembers fit poorly greyed out.
4. **Larger pixels**: averaging to pixels from 10 to 80 m.
5. **Recovery**: unmixing the larger pixels and comparing with the average of the 5 m pixels inside
   them.

To follow along with the write up, visit the knowledge centre:
https://knowledge.wyvern.space/docs/tutorials/python/pixel_size_unmixing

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

**Scene:** Dragonette-002 over Al Jawf, Saudi Arabia, 8 May 2025.

Questions or ideas? Join the
[GitHub Discussions](https://github.com/Nrevyw/wyvern-public-resources/discussions).
