### Importing Files
The user can select one or several files for the analysis of long-term recordings. Available and tested EEG formats are:
* Generic standard formats (*.rec, *.edf)
* Nicolet Files (*.eeg)
* EPILEPSIAE file format (*.data)
* Neuralynx Files (*.ncs)
* Plexon Files (*.plx)
* Axon binary Files (*.abf)
* EEGLAB files (*.set)
* Micromed files (*.trc)
* Customized MATLAB Files (*.mat)

Furthermore, RIPPLELAB includes the open source FieldTrip (Oostenveld et al. 2011) scripts to open EEG formats. However, not all the formats listed by FieldTrip have been tested.

### Including a new file
a. To include a new file to RIPPLELAB select the Open Data icon in the toolbar menu or go to File > Open Data on the RIPPLELAB’s main figure

![](https://github.com/BSP-Uniandes/RIPPLELAB/blob/master/Documents/Help/figures/3_open.png?raw=true)

b. Then, the Select Channels Window is displayed

c. Go to the +Files button in the Select Channels Window

d. Select the file or files to open. Only select files of the same format when selecting multiple files.
When more than one file has been selected, only the common electrodes will be visible. If there is not common electrodes, the Channels list will be empty.

e. The selected file will be displayed in the File to display popup menu in the Select Channels Windows.

### Removing a File
f. If multiple files have been selected and you want to remove one file of the list, then click on the –Files button in the Select Channels Window and select the file to remove.

g. If you want to remove all the files or the file selected, then click the Clear Info button in the Select Channels Window

![](https://github.com/BSP-Uniandes/RIPPLELAB/blob/master/Documents/Help/figures/4_select.png?raw=true)

### About the customized MATLAB Files
RIPPLELAB has the possibility to open customized MAT files, but this files need to be organized in the appropriate structure to be correctly opened. 

The correct File MAT file structure required by RIPPLELAB to be opened is:

* The custom MATLAB * File (*.mat) for RIPPELAB is a structure with two fields: Header and Data.
* The Data field is an nxm matrix with n samples and m channels.
* Header is another structure with four fields:

    **Sampling**, a vector of sampling rates in Hz for each channel,

    **IniTime** which is a vector of the initial time of the register ([HH mm SS.ms]),

    **Samples** representing the number of samples in a channel,

    **Labels** which is a cell vector of strings with the channel names.

Nevertheless, when a MAT file with different file structure is selected, then the Convert *.mat files window is opened to convert MAT files to the appropriate format.

![](https://github.com/BSP-Uniandes/RIPPLELAB/blob/master/Documents/Help/figures/5_convert.png?raw=true)

In this window, you can select the variable corresponding to data, scale, sampling rate and labels. Also, you can add this information manually for the scale, sampling rate, labels and start time. Each parameter includes a help button for specific information.

After selecting the appropriate parameters, three options are available:

* Load MAT file Button: When this option is selected, the data is loaded in the Select Channels window once.
However, the file structure is not retained for future sessions. Thus, the next time RIPPLELAB opens this file,
the file parameters must be introduced again.

* Save MAT file Button: When this option is selected, the system ask to save a new file with the customized MAT
file structure. This option do not load the data info into the Select Channels window, and it must be selected
as a new file again. However, the file structure is retained for future sessions. Thus, the next time RIPPLELAB
opens this file, the file parameters do not must be introduced again.

* Cancel Button: This option ignores all the parameters and returns to the previous window.

### Channel Selection
After file selection, the respective electrodes are going to be presented in the Channels List. One or multiple electrodes can be selected for further analysis

* To include channels to process, select them form the Channels list and click on the Add button.
* To remove a selected channel, click on the electrode in the Selected Channels table and click on the Remove button.
* The order in which the electrodes are displayed on the Selected Channels table is the order in which the electrodes are going to be visualized or processed. If you want to change this order, then click on the respective electrode and click on the _Up_ or the _Down_ buttons:

![](https://github.com/BSP-Uniandes/RIPPLELAB/blob/master/Documents/Help/figures/6_selectCh.png?raw=true)

### Montage selection
Electrode montages can be included in RIPPLELAB’s channel list. For this, click on the +Montage button in the _Select Channels_ window and the _Assembly Channels_ Window will be displayed 

![](https://github.com/BSP-Uniandes/RIPPLELAB/blob/master/Documents/Help/figures/7_assemble.png?raw=true)

* In the Assembly Channels Window you can select the Bipolar (a) or average (b) montages on the Montage popup list. Whereas the Bipolar option only gives the possibility to select two channels, the Average option give the chance to select multiples electrodes to build the average reference.

* An additional option on the Montage popup list is to load a previous built montage selecting the _Load_ option. This will open the file explorer to search for a *rmtg file with the montage configuration.

* Click on the OK button to include the new montage on the Channels List.

* Click on the Save button to save the new montage. This will open the file explorer to save a *rmtg file with the montage configuration.

* Click on the Cancel button to return to the previous window ignoring any selection.## Importing Files
The user can select one or several files for the analysis of long-term recordings. Available and tested EEG formats are:
* Generic standard formats (*.rec, *.edf)
* Nicolet Files (*.eeg)
* EPILEPSIAE file format (*.data)
* Neuralynx Files (*.ncs)
* Plexon Files (*.plx)
* Axon binary Files (*.abf)
* EEGLAB files (*.set)
* Micromed files (*.trc)
* Customized MATLAB Files (*.mat)

Furthermore, RIPPLELAB includes the open source FieldTrip (Oostenveld et al. 2011) scripts to open EEG formats. However, not all the formats listed by FieldTrip have been tested.

### Including a new file
a. To include a new file to RIPPLELAB select the Open Data icon in the toolbar menu or go to File > Open Data on the RIPPLELAB’s main figure

![](https://github.com/BSP-Uniandes/RIPPLELAB/blob/master/Documents/Help/figures/3_open.png?raw=true)

b. Then, the Select Channels Window is displayed

c. Go to the +Files button in the Select Channels Window

d. Select the file or files to open. Only select files of the same format when selecting multiple files.
When more than one file has been selected, only the common electrodes will be visible. If there is not common electrodes, the Channels list will be empty.

e. The selected file will be displayed in the File to display popup menu in the Select Channels Windows.

### Removing a File
f. If multiple files have been selected and you want to remove one file of the list, then click on the –Files button in the Select Channels Window and select the file to remove.

g. If you want to remove all the files or the file selected, then click the Clear Info button in the Select Channels Window

![](https://github.com/BSP-Uniandes/RIPPLELAB/blob/master/Documents/Help/figures/4_select.png?raw=true)

### About the customized MATLAB Files
RIPPLELAB has the possibility to open customized MAT files, but this files need to be organized in the appropriate structure to be correctly opened. 

The correct File MAT file structure required by RIPPLELAB to be opened is:

* The custom MATLAB * File (*.mat) for RIPPELAB is a structure with two fields: Header and Data.
* The Data field is an nxm matrix with n samples and m channels.
* Header is another structure with four fields:

    **Sampling**, a vector of sampling rates in Hz for each channel,

    **IniTime** which is a vector of the initial time of the register ([HH mm SS.ms]),

    **Samples** representing the number of samples in a channel,

    **Labels** which is a cell vector of strings with the channel names.

Nevertheless, when a MAT file with different file structure is selected, then the Convert *.mat files window is opened to convert MAT files to the appropriate format.

![](https://github.com/BSP-Uniandes/RIPPLELAB/blob/master/Documents/Help/figures/5_convert.png?raw=true)

In this window, you can select the variable corresponding to data, scale, sampling rate and labels. Also, you can add this information manually for the scale, sampling rate, labels and start time. Each parameter includes a help button for specific information.

After selecting the appropriate parameters, three options are available:

* Load MAT file Button: When this option is selected, the data is loaded in the Select Channels window once.
However, the file structure is not retained for future sessions. Thus, the next time RIPPLELAB opens this file,
the file parameters must be introduced again.

* Save MAT file Button: When this option is selected, the system ask to save a new file with the customized MAT
file structure. This option do not load the data info into the Select Channels window, and it must be selected
as a new file again. However, the file structure is retained for future sessions. Thus, the next time RIPPLELAB
opens this file, the file parameters do not must be introduced again.

* Cancel Button: This option ignores all the parameters and returns to the previous window.

### Channel Selection
After file selection, the respective electrodes are going to be presented in the Channels List. One or multiple electrodes can be selected for further analysis

* To include channels to process, select them form the Channels list and click on the Add button.
* To remove a selected channel, click on the electrode in the Selected Channels table and click on the Remove button.
* The order in which the electrodes are displayed on the Selected Channels table is the order in which the electrodes are going to be visualized or processed. If you want to change this order, then click on the respective electrode and click on the _Up_ or the _Down_ buttons:

![](https://github.com/BSP-Uniandes/RIPPLELAB/blob/master/Documents/Help/figures/6_selectCh.png?raw=true)

### Montage selection
Electrode montages can be included in RIPPLELAB’s channel list. For this, click on the +Montage button in the _Select Channels_ window and the _Assembly Channels_ Window will be displayed 

![](https://github.com/BSP-Uniandes/RIPPLELAB/blob/master/Documents/Help/figures/7_assemble.png?raw=true)

* In the Assembly Channels Window you can select the Bipolar (a) or average (b) montages on the Montage popup list. Whereas the Bipolar option only gives the possibility to select two channels, the Average option give the chance to select multiples electrodes to build the average reference.

* An additional option on the Montage popup list is to load a previous built montage selecting the _Load_ option. This will open the file explorer to search for a *rmtg file with the montage configuration.

* Click on the OK button to include the new montage on the Channels List.

* Click on the Save button to save the new montage. This will open the file explorer to save a *rmtg file with the montage configuration.

* Click on the Cancel button to return to the previous window ignoring any selection.

### Load channels
Selected electrodes can be further processed by displaying the signals for pre-analysis or by processing the HFO detection without previous visualization.

* To display the signals, click on the Display Ch button in the Select Channels window.
* To save Channel information and load the channels only when HFO analysis is performed, click on the Apply button in the Select Channels window.

> It is important to note that RIPPLELAB is set to load all the selected data into memory to further processing. Hence, with working with large files is recommended to select only specific time segments of the focus channels to analyse.

* To load only a signal segment, click on the Load Segment button to enable the segment controls of the Load Time Box. You can select the start and the end time of the signals to be loaded. Please take in account that start and end time are set in minutes.

* If a segment is selected and you want to load the complete signal, then click on the Load Complete Button to set the start and end times to the first and last sample of the data. The data size which RIPPLELAB is capable to load depends on the free memory of the system.

* If data size is larger than 95% of the free memory available, then RIPPLELAB aborts the load and displays a warning message.

* If data size is larger than 50% of the free memory available, then RIPPLELAB displays a warning message indicating this fact and suggest to reduce the data length. To select a shorter data segment click <Yes> in this Message; if you want to continue, then select <No>

* If you have selected to continue the load, a warning message indicating the data size to load is presented. You can abort the load by selecting <No> if the data is too big for the required process. The time required to load the selected channels varies depending on the characteristics of the EEG format to load, the RAM memory of the computer and the number of channels and samples of the data. This time fluctuates between some milliseconds and some minutes if data is too large.
