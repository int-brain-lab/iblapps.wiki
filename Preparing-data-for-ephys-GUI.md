In order to use the alignment GUI specific datasets with given names and dimensions must be provided. An overview of expected input can be seen in the dataset types section

Here we provide some information and example code snippets that we hope can help convert your data into the correct format for the GUI. A word of warning, the ibllib code base and the alignment gui have been developed and extensively tested with the Neuropixel 2 probe. While we have attempted to design the code to be generalisable to different probe types and channel layouts, there may. If you find you are having problems, please post an issue and we will do our best to 

## Preparing Ephys data
The following code snippet can be used to convert ephys data acquired using spikeglx and spikesorted using kilosort into the correct format for the GUI
```
from pathlib import Path
from atlaselectrophysiology.extract_files import extract_data

# Path to KS2 output
ks_path = Path('C:/Users/Mayo/Downloads/FlatIron/SWC_023/KS2')

# Path to raw ephys data
ephys_path = Path('C:/Users/Mayo/Downloads/FlatIron/SWC_023/raw_ephys_data')

# Save path
out_path = Path('C:/Users/Mayo/Downloads/FlatIron/SWC_023/alf')

extract_data(ks_path, ephys_path, out_path)
```



## Preparing ephys data
This code can be used 
Note has been developed and only thoroughly tested on Neuropixel 2 geometry probes.

 See section for overview of different data sets

## Channel.localCoordinates

## Preparing histology data

# Within IBL we use lasagna for tracing our tracks
- Important that do not apply any rotations, flips, mirrors when tracing electrodes
- Final xyz_picks are in the registered space
 - do tracing in histology image that has been registered to Allen reference atlas (this is what IBL does so code defo works for this 👍 
 - do tracing in original image and apply transform using elastix
Once you have the pts output from lasagna you can generate the xyz_picks.json file in correct bregma reference space using the following code snippet

```
from ibllib.pipes.histology import load_track_csv
from pathlib import Path
import json
file_track = r'Path to lasanga csv file'
xyz = load_track_csv(file_track) * 1e6
xyz_picks = {'xyz_picks': xyz.tolist()}
output_path = Path(r'folder to save to')
with open(Path(output_path, 'xyz_picks.json'), "w") as f:
    json.dump(xyz_picks, f, indent=2)
```
