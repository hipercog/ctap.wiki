# PeerJ Publication
Extensive documentation is available in the open access peer reviewed publication for CTAP:
> Cowley, B., Korpela, J., Torniainen, J., (forthcoming), Computational Testing for Automated Preprocessing: a Matlab toolbox for better electroencephalography data processing.

This paper contains a schematic of pipeline specification (Fig.2); numerous examples of advanced ways to use the pipe (Tab.1); and a description of key steps from the motivating example included in the repo.


# Structure of CTAP
The figure below shows an informal conceptual map of the CTAP framework structure and usage. This gives an indication of the structure of relationships between parts of CTAP.

[![Concepts of CTAP](images/CTAP_architecture_coggle.png "Click to enlarge")](images/CTAP_architecture_coggle.png)
***Figure 1. A relational map for concepts of CTAP***

## CTAP output folder structure

Start from the root directory ./ of the CTAP output. Notes on folder structure: 

* the folders ./1_[NAME] to ./N_[NAME] represent the ‘stepSets’ of the CTAP pipe, and hold the EEG data saved after each stepSet. Data saved at each step can be loaded again for manual processing, if the user requires. Thus there is no exclusion between the automated approach of CTAP, and the manual approach advocated by e.g. EEGLAB

* ./export can hold exported features (csv or SQL), or extracted non-EEG signals (e.g. EDA)

* ./features can hold extracted features, e.g. band powers, in .mat files

* ./logs holds log files and text files of results, e.g. rejected channels

* ./quality_control contains figures describing preprocessing output, e.g. bad IC topoplots. Inside ./quality_control, the directory hierarchy is as follows:

    * Functionality directories, e.g. CTAP_peek_data

        * Preprocessing step directories (i.e. which set and step number a particular function was called, e.g. set4_fun2)

        * Directories for each subject, containing figures from the function (if only one figure per subject, no per-subject directories are created)

# Examples of how to use CTAP
The core function for pipe processing is designed to use functions named `CTAP_*()`, as these are defined to have a fixed interface. They take two arguments: data (`EEG`) and configuration struct (`Cfg`); and they return the same after any operations.

For _expert users_, ctapeeg functions can also be called from the pipe, but they don't use same interface so don't give back the `Cfg`. In fact, any function can be used, if it accepts the interface: `[i_EEG, i_Cfg_tmp] = stepSets(i). funH{k}(i_EEG, fun_varargs{:});`

## `detect` and `reject` functionality
The figure below shows a schema of the operation of a simplified pipe for detection and rejection of bad channels. Data 'rejection' can, technically speaking, be either correction of artefacts, or simply deletion of the offending data. In this case only deletion is performed - interpolation of the bad files could be included at any point after rejection.

[![CTAP detect and reject pipe schema](images/detect_reject_schema.png "Click to enlarge")](images/detect_reject_schema.png)
***Figure 2. CTAP detect and reject pipe schema***

Important to note is that most of these operations will run automatically due to the extensive defaults in CTAP. Nevertheless, for best results the most important place to pay attention is the precise method used for detection, and its parameters. Using `CTAP_peek_data()` to assess the amplitude histograms of the channels could help to set extreme value parameters, for example. Also the user should pay close attention to the visualizations created by the detect and reject functions, which plot their output to the quality control directory. [See here for more on quality control.](https://github.com/bwrc/ctap_dev/wiki/Quality-Control-output-checks)

Detection and rejection of bad epochs, independent components, and segments will work quite similarly to bad channels. They each provide different functionality at the detection level, which is clearly documented in the relevant functions: `ctapeeg_detect_bad_epochs()`, `ctapeeg_detect_bad_comps()`, or `CTAP_detect_bad_segments()`.