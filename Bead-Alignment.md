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
```
-------------------------------------------------------
| Input              | Output                          |
-------------------------------------------------------
|BrainScanner Folder | BrainScanner/CameraData.txt     |
-------------------------------------------------------
|                    | BrainScanner/LabJackData.txt   |
-------------------------------------------------------
```

Note: `handles` structure is automatically generated and updated to store the handles of GUI components in MATLAB. The fields in the `handles` structure are named according to the tags of the corresponding GUI components. Example: if you have a button in your GUI with the tag `button1`, you can access it using `handles.button1`. 

## /projects/LEIFER/communalCode/3dbrain/Gui/
    1. Sets the variable gut_Singleton to 1 (meaning that GUI should behave as singleton) 
    2. Creates structure for GUI configuration settings.This includes: 
            * 'gui_Name': The name of the GUI, set to the name of the MATLAB file (m-file).
            * 'gui_Singleton': Whether the GUI should be a singleton (set to 1 or 0).
            * 'gui_OpeningFcn': The function to be called when the GUI is opened.
            * 'gui_OutputFcn': The function that produces the output from the GUI.
            * 'gui_LayoutFcn': A function for layout if it's using a custom layout (not used here, set to []).
            * 'gui_Callback': A placeholder for a callback function (initialized as an empty array).
    3. If there are input arguments (nargin is true/non-zero) and the first argument is a string (ischar(varargin{1})), this string is converted to a function handle and set as the callback function for the GUI.
    4. Runs the GUI. If there are output arguments expected (nargout is true/non-zero), it calls gui_mainfcn and assigns the outputs to varargout. If no output arguments are expected, it simply runs gui_mainfcn with the GUI state and any additional input arguments.

### function alignment_gui_OpeningFcn(hObject, eventdata, handles, varargin)
      Used to initialize the GUI alignment_gui, set the default command line output, update the handles structure, configure a mouse button down callback, optionally set the mouse pointer appearance, and turn off panning

### function varargout = alignment_gui_OutputFcn(hObject, eventdata, handles)
      Performs initializations, guides the user for testing purposes, allows the user to select a folder, extracts and organizes image data, initializes GUI components, and updates the initial plots


### function left_Callback(hObject, eventdata, handles)
      Defines a callback function for the left button in the GUI, which decreases the current frame number by one, updates the display, and then updates any plots or images shown in the GUI accordingly

### function right_Callback(hObject, eventdata, handles)
      Defines a callback function for the right button in the GUI, which increases the current frame number by one, updates the display, and then updates any plots or images shown in the GUI accordingly

### function showplots(handles)
      Updates the display of four image plots in the GUI, along with annotations for point. Considered user choices for additional annotations and updates the displayed count of annotated points. This function is typically called in response to user interactions to refresh the display

