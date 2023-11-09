`input_folder` = folder with `hiResData.mat` (traditionally same as input folder for Flash Finder Step)

`output_folder` = `<input_folder>/output_segment`

hiResData.mat has a key `stackIdx` with |`n_frames`| values, each representing a stack index (possibly z-frame indices of the 3d structure?), say from 1 to `z_max`.

parameters:
  - `num_align` - no. of alignments to handle in one go, between 1 and `z_max`.
  - `num_seg` - no. of segmentations to handle in one go, between 1 and `z_max`.
  - `num_lim` - some kind of limit passed to the segmentation step (`neuron_detect_hess.py`)

output_folder
  - 1 sbatch job for **Straightening** ("`strait_start`") in a 1 hour allocation
    - `runStraightStartNew.sh <input_folder>` -> `matlab clusterStraightenStart_v3 <input_folder>`
         - produces `startWorkspace.mat` and `LowMag/cam1flashTrack.mat` files.
  - Multiple sbatch jobs for **Alignment** ("`align_<start>_<num_align>`"), that wait for `strait_start` to finish, divide up the range from 1 to `z_max`, each allocated for 4 hours, each running:
    - `python HighResFlow.py --folder <input_folder> --v_idx <start> --len <num_align>`
      - Creates files of the form:
        - `flow_folder/<yyyymmdd_HHiiss_i>.pkl`
        - `aligned_volume/<yyyymmdd_HHiiss_i>.pkl`

  - 1 sbatch job for **Alignment Aggregation** ("`align_compile`") in a 1 hour allocation
    - `python compile_align_images.py --folder <input_folder>`
      - Simply lists all `*.pkl` files in `aligned_volumes/` folder and saves as `aligned_volumes/filenames.pkl`

  - Multiple sbatch jobs for **Segmentation** ("`seg_<start>_<num_seg>`"), that wait for `align_compile` to finish, divide up the range from 1 to `z_max`, each allocated for 4 hours, each running:
    - `python neuron_detect_hess.py --datafolder <input_folder> --v_idx <start> --len <num_seg> --num_lim <num_lim>`
  - 1 sbatch job for **Segmentation Aggregation**
    - `runWormCompilePointStats.sh <input_folder>`
    (This seems to be disabled for right now?)

  each of these jobs write their stdout/stderr to `<output_folder>`