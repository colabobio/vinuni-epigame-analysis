# Analysis of VinUni epigame dataset

Analysis of the epigame data. 

## Creating conda environment

The file requirements.txt list all the packages needed by these notebooks. It is recommended to use conda to create an environment with all this packages. 

First, install miniconda (or anaconda):

https://docs.anaconda.com/free/miniconda/

Clone this repo:

```
git clone https://github.com/colabobio/vinuni-epigame-analysis.git
```

And the create the environment installing the listed requirements from the conda-forge channel:

```
cd vinuni-epigame-analysis
conda create --name vinuni --file requirements.txt --channel conda-forge
```
```