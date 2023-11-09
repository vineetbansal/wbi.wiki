### What does this section likely do? 
1. Isolates or identifies the head section of the worm from the rest of its body in a series of images. 
2. Identifies the centerlines (perhaps the ventral cord) of the worm's nervous system, which runs down the middle of its brain, using the data collected from high-magnification microscopes. (Perhaps done to gain detailed images or measurements of the worm's neural anatomy. 
3. After identifying the centerline, the image of the worm's head is manipulated so that this line is straightened. This is done by applying a digital transformation to the image to reorient the head for easier study or comparison.

### Segmentation scripts run on Slurm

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

### Himag_cline.py
```
        1. Generates different folders: Neuron_cline_result (partially empty), ClStraight_{date}
        2. Runs through every volumes first and asks user to annotate more volumes. 
        3. Prompts user to annotate centerline by hand, and to plot a polygon of the area containing neurons. 
```
    Note: There's an error in line `1951`. The `human_annotate_direction()` is not a function of Neuron_cline class but that of worm_cline. If you change the default values of the parameters, lot more errors are likely to emerge. 

There are cases where centerlines are likely to be flipped. In these cases, you are to set the method argument to 2 and set the flip_mode argument to human, which will most likely prompt for some sort of user input. This is supposed to flip centerline in all indices in the range provided through command line arguments

But this requires a trained model to be located in `BrainScanner.../neuron_cline_result/cline_template/tp_2.pt` which is missing. So the entire process fails. 
