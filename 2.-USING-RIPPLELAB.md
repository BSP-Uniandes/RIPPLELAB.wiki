The complete procedure for detection and analysis of HFOs through RIPPLELAB consists of several steps that are presented in the following subsections and are summarized in Fig 1. The steps to use the RIPPLELAB interface are:
> Step 1: Import Files to read

> Step 2: Pre-processing

> Step 3: HFO detection

> Step 4: HFO validation by visual inspection

> Step 5: Save analysis

![](https://github.com/BSP-Uniandes/RIPPLELAB/blob/master/Documents/Help/figures/1_steps.png?raw=true)

# Run RIPPLELAB
To open RIPPLELAB main GUI, several options are available:
a. If RIPPLELAB files are in the MATLAB path, write the script name on the workspace. `p_RippleLab`
b. If files are not in the MATLAB path, you must select the RIPPLELAB location on the MATLAB current Folder.

Starting the application will bring the main window figure
![](https://github.com/BSP-Uniandes/RIPPLELAB/blob/master/Documents/Help/figures/2_main.png?raw=true)

## Importing Files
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