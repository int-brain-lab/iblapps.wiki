In order to use the alignment GUI specific datasets with given names and dimensions must be provided. An overview of expected input can be seen in the dataset types section

Here we provide some information and example code snippets that we hope can help convert your data into the correct format for the GUI. 

A word of caution. The alignment GUI and ibllib-repo codebase that it relies on heavily, have been developed and extensively tested with data collected using the Neuropixel 2 probe. While we have attempted to design the code to be generalisable to different probe types and channel layouts, we cannot guarantee that things will transform smoothly. If you find you are having problems, please post an issue and we will do our best to address the problems!

## Preparing Ephys data
The following code snippet can be used to convert ephys data acquired using spikeglx and spikesorted using Kilosort into the correct format for the GUI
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

Depending on the parameter settings used in Kilosort we have found that the `channels.localCoordinates.npy` file output by this code 

## Preparing Histology data
### Probe tracing with Lasagna
This code can be used 
Note has been developed and only thoroughly tested on Neuropixel 2 geometry probes.

 See section for overview of different data sets

## Channel.localCoordinates

## Preparing histology data
Coordinates in the ephys alignment GUI are given with respect to bregma with x == ML, y ==  AP and z == DV. Bregma is defined to be located at a distance of ML =  5739 um, AP = 5400 um and DV = 332 um from the front, top, left corner of the Allen CCF data volume.

The following code snippets can be used to transform between Bregma coordinate space (origin bregma) and CCF coordinate space (origin front, top, left corner of Allen CCF)

```
import ibllib.atlas as atlas
import numpy as np

# resolution of Allen CCF atlas
res = 25
brain_atlas = atlas.AllenAtlas(res)

###################################################
# Transform coords from CCF origin to Bregma origin
# N.B. x == ML, y == AP, z == DV
# example coordinates in um with CCF origin 
ccf_xyz = np.array([[3000, 4000, 3000], [6000, 6000, 500] ], dtype=np.float)
bregma_xyz = brain_atlas.ccf2xyz(ccf_xyz)
                                  
###################################################                                  
# Transform coords from Bregma origin to CCF origin
# example coordinates in um with Bregma origin
bregma_xyz = np.array([[2000, 4000, 0], [4000, -1000, -4000]])
ccf_xyz = brain_atlas.xyz2ccf(bregma_xyz)
```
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
