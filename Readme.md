Pleasant Lake worked Flopy example
-----------------------------------------------
This repository contains a worked example of the Pleasant Lake problem (Fienen et al., 2022) that demonstrates the use of the [Flopy Python Package](https://github.com/modflowpy/flopy) to assemble a [MODFLOW 6](https://www.usgs.gov/software/modflow-6-usgs-modular-hydrologic-model) groundwater flow model with external array input and advanced boundary conditions.

![Tests](https://github.com/DOI-USGS/pleasant-lake-flopy-example/actions/workflows/test.yaml/badge.svg)
[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/DOI-USGS/pleasant-lake-flopy-example/HEAD?labpath=pleasant-lake-flopy-example.ipynb)
[![Project Status: WIP – Initial development is in progress, but there has not yet been a stable, usable release suitable for the public.](https://www.repostatus.org/badges/latest/wip.svg)](https://www.repostatus.org/#wip)

## Running the example
There are two ways to run the example:

1) [online via Binder](https://mybinder.org/v2/gh/DOI-USGS/pleasant-lake-flopy-example/HEAD?labpath=pleasant-lake-flopy-example.ipynb)
2) Locally on your computer, after creating a suitable python environment

### Running the example locally

1) Download and install the 64-bit [Anaconda python distribution](https://www.anaconda.com/distribution/) or [Miniconda](https://docs.conda.io/en/latest/miniconda.html)

  * Anaconda comes with a larger selection of popular data science and scientific packages, making it ideal for those who use python frequently for scientific computing.
  * Miniconda is a minimal installer with a much smaller footprint, making it ideal for those who only want to run this example.
  * **Make sure to install Anaconda or Miniconda to your username** (not at the system level). 

2) Create a [Conda environment](https://docs.conda.io/projects/conda/en/latest/user-guide/concepts/environments.html)

    Open an Anaconda Command Prompt on Windows or a terminal window on OSX and point it to the location of ``environment.yml`` and enter:

        conda env create -f environment.yml

    **Note:** if the above line executes too slowly, try installing [Mamba](https://mamba.readthedocs.io/en/latest/) and using that instead, i.e.

        mamba env create -f environment.yml

3) Activate the environment
    
    Open an Anaconda Command Prompt on Windows or a terminal window on OSX and enter:

        conda activate flopy_example

4) Run the Notebook

    Make sure that the command window with the conda environment activated is pointed at this folder, or any higher location in the file system. Then enter:

        jupyter notebook

    A new browser tab should pop up with the Jupyter file browser. Navigate to ``pleasant-lake-flopy-example.ipynb`` and click on it. For more information on Jupyter Notebooks, refer to the documentation: https://jupyter.org.

    **Note:** Running the model through Flopy (as in the Notebook) requires a MODFLOW 6 executable. The notebook downloads one into a local ``bin/`` folder (if it isn't already there) using Flopy's [get_modflow](https://flopy.readthedocs.io/en/latest/md/get_modflow.html) utility, which fetches a pinned release of the [MODFLOW-ORG/executables](https://github.com/MODFLOW-ORG/executables) distribution, so an internet connection is needed the first time the notebook is run. The same executable can also be installed from the command line with ``get-modflow --release-id 30.0 --subset mf6 bin``.

### References
Fienen, M.N., Haserodt, M.J., Leaf, A.T., Westenbroek, S.M., 2022, Simulation of Regional Groundwater Flow and Groundwater/Lake Interactions in the Central Sands, Wisconsin: U.S. Geological Survey Scientific Investigations Report 2022-5046, http://doi.org/10.3133/sir20225046

### How to cite this example:
*Groundwater* Technology Spotlight article:  
Leaf, A.T. and Fienen, M.N. (2022), Flopy – the Python interface for MODFLOW. Groundwater (in revision), xx: xxx-xxx. https://doi.org/10.1111/gwat.xxxxx

USGS Software release citation:  
Leaf, A.T. and Fienen, M.N. (2022). Pleasant Lake worked Flopy example, version 0.1, U.S. Geological Survey Software Release (IP-143803; in review), 1 Sept 2022. https://doi.org/10.5066/P9EFHF9H

Disclaimer
----------

This software is preliminary or provisional and is subject to revision. It is
being provided to meet the need for timely best science. The software has not
received final approval by the U.S. Geological Survey (USGS). No warranty,
expressed or implied, is made by the USGS or the U.S. Government as to the
functionality of the software and related material nor shall the fact of release
constitute any such warranty. The software is provided on the condition that
neither the USGS nor the U.S. Government shall be held liable for any damages
resulting from the authorized or unauthorized use of the software. It is the responsibility of the user to check the accuracy of the results.

Any use of trade, firm, or product names is for descriptive purposes only and does not imply endorsement by the U.S. Government.