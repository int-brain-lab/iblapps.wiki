## Preparing ephys data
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
