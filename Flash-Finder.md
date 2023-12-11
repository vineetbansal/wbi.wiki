Assume path to data is `/path/to/data`. `/path/to/data` is the one that has `sCMOS_Frames_U16_1024x512.dat` (huge, ~50G) directly inside it.

Slurm script that is submitted to `della`:

```
pwd
#### current git: 5e793906a042601884f2fc0699f7c95a0758db0e

#### current git: * master 5e79390 [origin/master: ahead 2] add new pipeline to readme
####PATH SETUP####03:49PM on October 27, 2023
export CODE_HOME=/tigress/LEIFER/communalCode
umask 002 
####TIME SYNC####03:49PM on October 27, 2023
sbatch --mem=20000 --time=4:02:00 -J /path/to/data --mail-type=end,fail --mail-user=vineetb@princeton.edu --output="/path/to/data/outputFiles2023-10-27/datFlash-%J.out" --error="/path/to/data/outputFiles2023-10-27/datFlash-%J.err" /tigress/LEIFER/communalCode/3dbrain/PythonSubmissionScripts/runPythonInput.sh "/tigress/LEIFER/communalCode/3dbrain/TimeAlignment/highResTimeTraceAnalysisTriangle4.py 4000 /path/to/data "

sbatch --mem=2000 --time=4:02:00 -J /path/to/data --mail-type=end,fail --mail-user=vineetb@princeton.edu --output="/path/to/data/outputFiles2023-10-27/avFlash-%J.out" --error="/path/to/data/outputFiles2023-10-27/avFlash-%J.err" /tigress/LEIFER/communalCode/3dbrain/PythonSubmissionScripts/runMatlabInput.sh  "multipleAVIFlash('/path/to/data')" 
pwd
```

Why are there 2 Flash Finding scripts (one Python, one Matlab)?

### What's inside `/path/to/data` ?
  - `sCMOS_Frames_U16_1024x512.dat`
    - this is actually a serialized numpy array that can be read with `np.fromfile()`, with dtype `np.uint16`
    - each frame is 1024*512 in shape
  - `framesDetails.txt`
```
Timestamp	frameCount
138.218	27598
138.223	27599
138.228	27600
138.233	27601
138.238	27602
138.243	27603
138.248	27604
138.253	27605
138.258	27606
...
```
  - `other-frameSynchronous.txt`
```
Frame index	Piezo position (V)	Piezo direction (+-1)	Volume index	Ludl X	Ludl Y
27600	5.816438	-1	-1	80972	44483	
27601	5.890210	-1	-1	80972	44483	
27602	5.963982	-1	-1	80972	44483	
27603	6.038077	-1	-1	80972	44483	
27604	6.105728	-1	-1	80972	44483	
27605	6.145675	-1	-1	80972	44483	
27606	6.151795	-1	-1	80972	44483	
27607	6.132144	1	-1	80972	44483	
27608	6.093164	1	-1	80972	44483
...
```
  - `other-volumeMetadataUtilities.txt`
```
Volume index	First frame	Direction
```
  (header with no data in the one example I came across).

### Python Flash finding

`TimeAlignment/highResTimeTraceAnalysisTriangle4.py 4000 /path/to/data`

  4000 = no. of frames to read at once (script divides this by 6 for some reason).

Output of this script:

Assume:
 - `n_frames` = no. of lines in framesDetails.txt (minus header)
 - `cmos_frames` = no. of frames in sCMOS_Frames_U16_1024x512.dat

(1) `hiResData.mat` with the following data (in format suitable for `scipy.io.load()` and extra dimensions that can be ignored):
```
Vectors of size |n_frames|
xPos, yPos, Z, imageIdx, frameTime

Vector of size |cmos_frames|
imSTD, imAvg

Vector of size n (<=|cmos_frames|)
flashLoc
frame number(s) at which a flash started (the first frame each time we detected a flash)
```

### MATLAB Flash finding

In the `LowMagBrain*` folder inside `/path/to/data`, look for `*.avi` files.
Let's say we find `cam1.avi` -> generate `cam1flashTrack.mat` right next to it. This is an array going from 1..n_frames, with the values a the average intensity of the red channel (first of 3 channels) of the corresponding avi frame.