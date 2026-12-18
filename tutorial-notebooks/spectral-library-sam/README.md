# Spectral Angle Mapper with Python

Map quaking aspen, conifer and grass in a Wyvern scene of the Colorado Rockies by matching every
pixel to spectra from the USGS spectral library with the Spectral Angle Mapper.

The notebook walks through:

1. **Loading library spectra**: an aspen leaf, pine needles and grass from the USGS library,
   resampled to the Dragonette bands.
2. **The spectral angle**: a demonstration that halving the brightness of a spectrum leaves the
   angle unchanged, then the angle for the whole image with Spectral Python (SPy).
3. **Mapping the closest acceptable match**, and how much the threshold changes the map.
4. **Setting the threshold** with six check areas.
5. **Checking the result** against the LANDFIRE vegetation map, and seeing how much the choice of
   library entry changes it.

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
runs. It then reads a 1024 by 1024 window from the saved copy.

**Scene:** Dragonette-003 over the Flat Tops, northwestern Colorado, 21 August 2025. Conifer forest,
aspen stands and dry meadows grow side by side.

**Library:** [USGS Spectral Library Version 7](https://doi.org/10.3133/ds1035), downloaded from
[OpenSpecLib v0.0.6](https://github.com/null-jones/openspeclib/releases/tag/v0.0.6) into a
`usgs_library` folder.

**Comparison map:** LANDFIRE 2024 Existing Vegetation Type, read from the public LANDFIRE image
service for the crop only.

Questions or ideas? Join the
[GitHub Discussions](https://github.com/Nrevyw/wyvern-public-resources/discussions).
