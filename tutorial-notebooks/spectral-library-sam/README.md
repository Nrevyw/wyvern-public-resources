# Spectral Angle Mapper with Python

Build a small spectral library from sample areas of a Wyvern scene of lithium brine evaporation
ponds, then use the Spectral Angle Mapper to find every pixel with a similar spectral shape.

The notebook walks through:

1. **Choosing sample areas**: five reference areas to build the library, five check areas held
   back to test it, and one brown pond left out of the library.
2. **The spectral angle**: a demonstration that halving the brightness of a spectrum leaves the
   angle unchanged, then the angle for the whole image with Spectral Python (SPy).
3. **Mapping the closest acceptable match**, and how much the threshold changes the map.
4. **Setting the threshold**: the check areas show what a looser threshold gains, and the left out
   brown pond shows what it costs.
5. **Adding the missing surface** to the library, with a second brown pond as its check area, and
   matching the scene again.

To follow along with the write up, visit the knowledge centre:
https://knowledge.wyvern.space/docs/tutorials/python/spectral_library_sam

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

**Scene:** Dragonette-002 over the Salar de Atacama, Antofagasta Region, Chile, 15 December 2025.
Columns of lithium brine evaporation ponds at different stages give several distinct surfaces in
one image.

Questions or ideas? Join the
[GitHub Discussions](https://github.com/Nrevyw/wyvern-public-resources/discussions).
