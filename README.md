# Analysis of VinUni epigame dataset

Analysis of the epigame data in the manuscript "Evaluating Behavioral Parallelism and Cost Incentives in Voluntary Quarantine: A Randomized App-Based Epidemic Game at VinUniversity in Hanoi, Vietnam" ([medRxiv preprint](https://doi.org/10.64898/2026.10.06.26364443)).

## Instructions

First, download the data from the following zenodo repository:

https://doi.org/10.5281/zenodo.23094742

Put the data files under the ```data/216``` subfolder.

Then, tun the following Jupyter notebooks in order:

* 0-pre-processing
* 1-data-parsing
* 2-descriptive-statistics
* 3-data-models
* 3b-specification-robustness.ipynb
* 3c-prospective-belief-mapping.ipynb
* 4-network-analysis
* 4b-super-spreader-analysis.ipynb
* 5-post-epigame-feedback-analysis.ipynb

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