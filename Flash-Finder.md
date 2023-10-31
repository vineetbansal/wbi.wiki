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

### Python Flash finding

`TimeAlignment/highResTimeTraceAnalysisTriangle4.py 4000 /path/to/data`

  4000 = no. of frames to read at once (script divides this by 6 for some reason).

  `/path/to/data` = where to find `sCMOS_Frames_U16_1024x512.dat`

Looks for `sCMOS_Frames_U16_1024x512.dat`
  - this is actually a serialized numpy array that can be read with `np.fromfile()`, with dtype `np.uint16`
  - each frame takes up exactly 1MB of this file.
