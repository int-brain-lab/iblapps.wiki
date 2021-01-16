## IBL users installation instructions

### 1. Install unified IBL python environment
Follow these instructions https://github.com/int-brain-lab/iblenv to install a unified environment that is compatible with all IBL libraries being developed

### 2. Setup IBL credentials
Follow these instructions to configure ONE and Datajoint credentials that give automatic access to IBL data
* https://int-brain-lab.github.io/iblenv/one_docs/one_credentials.html
* https://int-brain-lab.github.io/iblenv/dj_docs/dj_credentials.html

### 3. Launching the GUI
The ephys alignment gui can be launched from a python terminal using the following commands

```
conda activate iblenv
python int-brain-lab\iblapps\atlaselectrophysiology\ephys_atlas_gui.py # or whatever the path to the ephys_atlas_gui.py file on your computer
```

## External users installation instructions

### 1. Create compatible python environment
First start by installing the latest version of Anaconda 64 bit and Git if not already installed

In an anaconda prompt type the following commands
```
mkdir int-brain-lab
cd int-brain-lab

git clone https://github.com/int-brain-lab/ibllib.git --branch develop ibllib-repo
git clone https://github.com/int-brain-lab/iblapps.git  --branch develop
git clone https://github.com/int-brain-lab/iblenv.git
git clone https://github.com/cortex-lab/phylib

conda env create -f ./iblenv/iblenv.yaml
conda activate iblenv
conda develop ./ibllib-repo
conda develop ./iblapps
conda develop ./phylib
```

### 2. Setup basic ONE credentials
Follow these instructions (https://int-brain-lab.github.io/iblenv/one_docs/one_credentials.html#using-the-one-setup-method) to set up a JSON parameter file (named _.one_params_). The only important field to fill out is the **CACHE_DIR** (this is where the GUI will look for the Allen Atlas files (see step 3)). All other fields should be kept as the default by pressing enter when prompted.

### 3. Download Allen Atlas 