### handles 
A structure that is automatically generated and updated to store the handles of GUI components in MATLAB. The fields in the handles structure are named according to the tags of the corresponding GUI components. Example: if you have a button in your GUI with the tag button1, you can access it using handles.button1.

### setappdata
Stores application-defined data within a graphics object. This allows you to associate extra data with a particular object.
Example: `setappdata(h, 'dataName', dataValue);`
h: is the handle of the graphics object where the data will be stored. Can be a figure, axes, uicontrol, or any other graphics object.
dataName: is a string that serves as the identifier or key for the data. This name is used to retrieve the data later with getappdata.
dataValue: data that you want to store. It can be any type of data, including numbers, strings, arrays, structures, or even other objects.

### getappdata
Retrieves application-defined data stored in a graphics object (often a figure, axes, or other GUI components).
Useful for storing and retrieving additional data associated with GUI components without having to modify the standard properties of those components.
Example: `data = getappdata(h, 'dataName');`
Here, h is the handle to the graphics object where the data is stored, and 'dataName' is the name (string) assigned to the data when it was stored using setappdata.

