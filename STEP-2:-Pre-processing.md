If data have been selected to be displayed, the RIPPLELAB’s main window allows you to visually explore the raw data and to compute different measures to better tune the HFOs detection algorithms.

![](https://github.com/BSP-Uniandes/RIPPLELAB/blob/master/Documents/Help/figures/2_main.png?raw=true)

* Visualization controls include [Visualization controls Box]:

     - Axis management: time window length

     - Amplitude scale.

     - The number of grids per window.

     - Determining the number of channels to be visualized.

     - Up/Down Selection

* Zoom and Grid [Fig 2: Zoom and Grid Options Box]:

* Horizontal Zoom in

* Horizontal Zoom out

* Panning

* Grid On/Off

* Alternation between relative time (reference to the initial time of the recording) and absolute time (real date and time if present) of the displayed segment of data. [Fig 2: Window’s Time Position Box]:

* Fast time navigation through the horizontal slider bar

To enable the Filter, Time-Frequency and PSD Panels, the Filter and Time-Frequency analysis must be performed. This is done using the Panel Display Controls [Panel Display Controls box]. In the Tools Panel popup list the option Filter, Time-Frequency and Cursor-Segment Analysis enables the specific options for each of these analyses.

## Filtering
The Filter option enables the Filter Tools

![](https://github.com/BSP-Uniandes/RIPPLELAB/blob/master/Documents/Help/figures/9_filtOptions.png?raw=true)

> RIPPLELAB executes the filter analysis over all the signal time of the selected channels. Hence, if the data is large, the time required to complete the filter analysis will take some time.

![](https://github.com/BSP-Uniandes/RIPPLELAB/blob/master/Documents/Help/figures/10_filtTools.png?raw=true)

* **NotchFilt Button**: This popup list selects a notch filter, which applies an fft/ifft filter removing the selected frequencies with a smoothed decay in the frequency domain. Specifically, this filter is only computed on all the channels in memory.

> The filtered data will replace the original data in the main axes

* **SelectCh Button**: This button opens a list to select the specific channels to filter with custom frequencies.

> The filtered data of the channels selected in this window will be visualized in a parallel panel to the original signal. [Filter Panel]:

> The filtered data will not replace the original data in the main axes.

* **All Ch Checkbox**: When this option is checked, the filter specifications are applied on all the channels in memory.

> The filtered data will replace the original data in the main axes.

* **Type**: This popup list selects the filter type to be applied: IIR (non-causal filter) or FIR (causal filter). The causal filter implements a Hamming-windowed FIR digital filter of 50th order and a cutoff attenuation specified at -6dB (Widmann et al. 2014). The non-causal filter employs a type-II Chebyshev IIR forward-backward digital filter, which has a passband ripple of no more than 1 dB and a stopband attenuation of at least 20dB, a cutoff attenuation specified at -3dB, and a second-order section implementation to maintain stability.

* **LowFreq and HighFreq**: Frequency cutoffs of the filter to be implemented. According the values, a filter category is implemented:

     - Low Pass Filter: LowFreq = Blank & HighFreq = Numeric value.

     - High Pass Filter: LowFreq = Numeric value & HighFreq = Blank.

     - Band Pass Filter: LowFreq = Numeric value & HighFreq = Numeric value & LowFreq < HighFreq

     Non-valid options:

     - LowFreq > HighFreq

     - LowFreq = Blank & LowFreq = Blank

     - Any numeric value > Nyquist Frequency (Sampling frequency / 2)

* **Set Button**: Applies the specific filter depending on the selected parameters

* **AmpScale Popoup List**: When the filter panel is visualized, this option controls the amplitude of the filtered signals.

* **Reset Button**: When the original data has been replaced by the filtered data. This option returns to the original signals.

* **Remove Channels Button**: This button displays a list to select the channels to be removed from the filter panel

## Time Frequency analysis

The Time-Frequency option enables the Time-Frequency Tools.

> RIPPLELAB executes the filter analysis only on the displayed segment of the signal. Hence, if the displayed signal is large, the time required to complete the filter analysis will take some time. For each time the displayed segment is computed, the Time-Frequency analysis is computed

![](https://github.com/BSP-Uniandes/RIPPLELAB/blob/master/Documents/Help/figures/11_tfTools.png?raw=true)

* **Channel list**: This control allows you to select the channel to compute the Time-Frequency analysis.

* **LowFreq and HighFreq**: Frequency boundaries for the Time-Frequency analysis. Frequencies must be LowFreq < HighFreq < Nyquist Frequency (Sampling frequency / 2)

* **ResFreq**: This control allows you to select the Frequency resolution. The numeric value corresponds to the number of frequency steps between the low frequency boundary and the high frequency boundary.

* **Aliasing Filter checkbox**: When this option is checked, an antialiasing filter is computed before the Time-Frequency analysis.

* **Compute button**: Computes the Time-Frequency analysis.
> The Time-Frequency analysis of the selected channel will be visualized in a parallel panel to the original signal.

> A warning message will be displayed indicating that the analysis may take some time.

* **ViewMethod list**: When the Time-Frequency panel is displayed, this option allows you to change the equalization of the Time-Frequency coefficients.

* **Colormap list**: When the Time-Frequency panel is displayed, this option allows you to change the colormap of the visualized Time-Frequency.

* **Scale**: This control requires a numeric value in the interval [0,1] which scales the Time-Frequency coefficients amplitude.

* **Set button**: Clicking in this button applies any changes established in the ViewMethod, Colormap and Scale controls.

## Cursors measures

The Cursor-Segment Analysis option enables the Cursor and Spectrum Tools.

![](https://github.com/BSP-Uniandes/RIPPLELAB/blob/master/Documents/Help/figures/12_cursorTools.png?raw=true)

* **Channel list**: This control allows you to select the channel to compute cursor measures and power spectrum.

* **Cursor_1 and Cursor_2 buttons**: These buttons enables and disables the cursors 1 and 2.

* **Cursor Measures**: These controls display different measures depending on the cursors position.

     - Cur1_x, Cur_2x, Cur1_y, Cur_2y: Display the cursors positions in the x and y axes.

     - TimeInt: Time interval between cursors in seconds.
     
     - AvgVal: Average amplitude value of the signal segment between cursors.

     - MinVal, MaxVal: Minimum and Maximum amplitude values of the signal segment between cursors.P a g e | 15

* Power Spectrum button: Computes the power spectrum of the signal segment between cursors, and it displays the analysis on the PSD Panel.

### Power spectrum
The PSD panel allows the user to set basic display options of the power spectrum graph.

![](https://github.com/BSP-Uniandes/RIPPLELAB/blob/master/Documents/Help/figures/13_psd.png?raw=true)

* **MinFreq and MaxFreq**: Frequency boundaries for the power spectrum analysis. Frequencies must be MinFreq < MaxFreq < Nyquist Frequency (Sampling frequency / 2).

* **Log10 checkbox**: Visualize Logarithmic or linear Frequency axis.

* **Set Button**: Clicking in this button applies any changes established in the MinFreq, MaxFreq and Log10 controls

* Move the cursors by grabbing the triangles on the cursor bars