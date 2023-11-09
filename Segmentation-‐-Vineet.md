`input_folder` = folder with `hiResData.mat` (traditionally same as input folder for Flash Finder Step)

`output_folder` = `<input_folder>/output_segment`

hiResData.mat has a key `stackIdx` with |`n_frames`| values, each representing a stack index (possibly z-frame indices of the 3d structure?), say from 1 to `z_max`.

parameters:
  - `num_align` - no. of alignments to create between 1 and `z_max`.
  - `num_seg` - no. of segmentations to create between 1 and `z_max`.

output_folder
  - 1 sbatch job for **Straightening** ("`strait_start`") that runs `runStraightStartNew.sh <input_folder>` in a 1 hour allocation
  - multiple sbatch jobs for **Alignment** ("`align_<start>_<n>`"), that wait for `strait_start` to finish, divide up the range from 1 to `z_max`, each allocated for 4 hours, each running:
    - `python HighResFlow.py --folder <input_folder> --v_idx <start> --len <n>`
  - 1 sbatch job for **Alignment Aggregation** ("`align_compile`") in a 1 hour allocation
    - `python compile_align_images.py --folder <input_folder>`

  each of these jobs write their stdout/stderr to `<output_folder>`