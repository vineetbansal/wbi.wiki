### What does this section likely do? 
1. Isolates or identifies the head section of the worm from the rest of its body in a series of images. 
2. Identifies the centerlines (perhaps the ventral cord) of the worm's nervous system, which runs down the middle of its brain, using the data collected from high-magnification microscopes. (Perhaps done to gain detailed images or measurements of the worm's neural anatomy. 
3. After identifying the centerline, the image of the worm's head is manipulated so that this line is straightened. This is done by applying a digital transformation to the image to reorient the head for easier study or comparison.


### submit_segmentationNew.py
Runs the following command on della: 

```
cd /projects/LEIFER/communalCode/HighMagNeuron/src
module load anaconda3/2020.11
python submit_pipeline.py --folder /tigress/LEIFER/PanNeuronal/20231024_WBI_test/BrainScanner_20231024_153302
```

### submit_pipeline.py
1. Loads the [highResData.mat](https://github.com/vineetbansal/wbi/wiki/Flash-Finder#python-flash-finding) and converts it into a dictionary.
```
{'__header__': b'MATLAB 5.0 MAT-file Platform: posix, Created on: Tue Nov  7 10:45:39 2023', '__version__': '1.0', '__globals__': [], 'dataAll': array([[(array([[1.0000e+00],
               [2.0000e+00],
               [3.0000e+00],            
               ...,
               [4.283988],
               [4.367423],
               [4.450537]]))                         ]],
      dtype=[('imageIdx', 'O'), ('frameTime', 'O'), ('flashLoc', 'O'), ('stackIdx', 'O'), ('imSTD', 'O'), ('imAvg', 'O'), ('xPos', 'O'), ('yPos', 'O'), ('Z', 'O')])}
```
2. Retrieves the field names from the `dtype` of the `dataAll` array in hiResData dictionary. 
2. Creates a mapping from field names to their index positions
2. Runs different sbatch jobs, including: 
```
        1. runStraightStart.sh: this runs the `clusterStraightenStart_v2` function with the first argument passed to the shell script - the `BrainScanner` folder in this case (can't find where the clusterStraightenStart_v2 is)
        2. HighResFlow.py: 
        3. compile_align_images.py
        4. neuron_detect_hess.py
```
### Himag_cline.py
```
        1. Generates different folders: Neuron_cline_result (partially empty), ClStraight_{date}
        2. Runs through every volumes first and asks user to annotate more volumes. 
        3. Prompts user to annotate centerline by hand, and to plot a polygon of the area containing neurons. 
```
    Note: There's an error in line `1951`. The `human_annotate_direction()` is not a function of Neuron_cline class but that of worm_cline. If you change the default values of the parameters, lot more errors are likely to emerge. 

There are cases where centerlines are likely to be flipped. In these cases, you are to set the method argument to 2 and set the flip_mode argument to human, which will most likely prompt for some sort of user input. This is supposed to flip centerline in all indices in the range provided through command line arguments

But this requires a trained model to be located in `BrainScanner.../neuron_cline_result/cline_template/tp_2.pt` which is missing. So the entire process fails. 
