input_folder = folder with `hiResData.mat` (traditionally same as input folder for Flash Finder Step)
output_folder = <input_folder>/output_segment

hiResData.mat has a key `stackIdx` with |`n_frames`| values, each representing a stack index (possibly z-frame indices of the 3d structure?),
from 1 to z_max.

parameters:
  - `num_align` - no. of alignments to create between 1 and `z_max`.
  - `num_seg` - 

output_folder
  - sbatch job ("strait_start") that runs `runStraightStartNew.sh <input_folder>` in a 1 hour allocation
    (writes stdout/stderr to output_folder)
  - sbatch scripts