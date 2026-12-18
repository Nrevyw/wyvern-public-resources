# Plant Health Condition with Python

In this notebook we calculate NDVI, CIrededge and PSRI for a Dragonette image of farmland in California's
Sacramento Valley, then read them together to tell green, ripening and fully senesced fields apart. You can follow it
on its own, but it builds on the
[index calculation tutorial](https://knowledge.wyvern.space/docs/tutorials/python/index_calculation)
and the [plant health indices](https://knowledge.wyvern.space/docs/documentation/use_cases/plant_health_indices)
article, so we recommend checking those out first.

The notebook walks through these steps.

1. Band selection, and how far the nearest Dragonette band sits from each index definition.
2. NDVI, CIrededge and PSRI, calculated from the
   [Wyvern Hyperspectral Index Library](https://knowledge.wyvern.space/hyperspectral_library)
   equations.
3. Six sample areas, used to choose the NDVI threshold for vegetation.
4. A summary table over the six areas, with a rule for when there is too little vegetation to
   report CIrededge or PSRI at all.
5. A check against the mean spectra.

To follow along with the write up, visit the knowledge centre at
https://knowledge.wyvern.space/docs/tutorials/python/vegetation_condition_indices

## Running the notebook

The notebook is self contained and installs what it needs with a `%pip install` cell, so there is no
environment to set up.

- Google Colab (easiest). Open it with the "Open in Colab" badge at the top of the notebook, then
  run the cells top to bottom.
- Local Jupyter. Open the notebook in JupyterLab or VS Code (Python 3.10 or newer) and run it.

The notebook is committed with its outputs already run, so you can read it through on GitHub without
executing anything. To regenerate them, run it top to bottom. It downloads what it needs itself.

## Data

A Wyvern Dragonette L2A surface reflectance scene from the
[Wyvern Open Data Program](https://opendata.wyvern.space/#/?.language=en). The notebook downloads
the whole scene once, a few gigabytes, into a folder named after it and skips the download on later
runs. It then reads a 1024 by 1024 window from the saved copy.

The scene is Dragonette-003 over the Sacramento Valley, California, 16 August 2025. It is late summer there,
so the window holds green, ripening and fully senesced fields side by side.

Questions or ideas? Join the
[GitHub Discussions](https://github.com/Nrevyw/wyvern-public-resources/discussions).
