### Labels: 
    0. Preliminary Setup 
    1. Bead Alignment 
    2. Flash Finder
    3. 
    4. 

### Terminal 1:
```
0,1. module load anaconda 
0,2. tigress/LEIFER/communalCode/3dbrain/PythonSubmissionScripts/wormAnalysis_makefile_forTigressdata2.sh
1,8. cd /projects/LEIFER/communalCode/3dbrain
1,9. python [PIPELINETRANSITION_convertLabViewOutputFiles.py](https://github.com/vineetbansal/wbi/wiki/Bead-Alignment#projectsleifercommunalcode3dbrainpipelinetransition_convertlabviewoutputfilespy) <BrainScannerFolder>
2,12. cd /projects/LEIFER/communalCode/3dbrain/PythonSubmissionScripts/
2,13. python submitWormFlashFinderNew.py
2,14. Follow steps 1 - 2 from FlashFinder section. 
```


### Terminal 2: 
```
0,3. ssh <username>@della
```

### Terminal 3: 
```
0,4. usr/licensed/matlab-R2021b/bin/matlab
       ## * Open Matlab
                0,5. Navigate to projects/LEIFER/communalCode
                0,6. path(pathdef)
                0,7. cd 3dbrain
                1,10. open 3dbrain/gui/alignment-guiNew.m
                1,11. Follow steps 4 - 11 from the Bead Alignment section. 
```