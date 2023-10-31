The goal for bead alignment is to get a consistent and ordered grid of point values which allows the program to find the transformations between each of the four channels (brightfield, mCherry, and GCaMP)

## /projects/LEIFER/communalCode/3dbrain/PIPELINETRANSITION_convertLabViewOutputFiles.py
    1. Takes the BrainScanner folder path as an command line argument
    2. Load data from a text file (framesDetails.txt), skips the first row, transposes the data, and assigns it to the variable        framesDetails. (framesDetails.txt has the following two headers: Timestamp, frameCount) 
    3. Extracts the second row or column from the framesDetails array, converts its data type to 32-bit integers, and assigns the result to the variable frameIndex.
    4. Creates a numpy array named 'CameraFrameData' where: 
            * The first column is the original frameIndex.
            * The second column is the normalized frameIndex (frameIndex-frameIndex[0]+1).
            * The third column is filled with the value 5.0.
            * The fourth column is filled with the value 1.
     5. Saves CameraFrameData in a txt file (CameraFrameData.txt) with headers Total Frames, Saved Frames, DC Offset, Image StDev
     6. Creates file named 'LabJackData.txt' and store np array of 0 in it. 

