# CTAP specification details

## CTAP pipeline specification
The CTAP pipeline specification specifies which _analysis steps_ are performed in which order. An example of an analysis step is e.g. filtering or bad channel detection. Analysis steps can further be grouped into sets of steps referred to as _step sets_. An intermediate save is done after each step set, providing a possibility run the whole pipe in smaller chunks. 
Below is a sample definition of a very small analysis pipe with two step sets:
```
i = 1; %stepSet 1
stepSet(i).funH = { @CTAP_load_data,...
                    @CTAP_load_chanlocs,...
                    @CTAP_tidy_chanlocs,...
                    @CTAP_reref_data,...
                    @CTAP_blink2event};
stepSet(i).id = [num2str(i) '_load_WCST'];
stepSet(i).srcID = '';

i = i+1;  %stepSet 2
stepSet(i).funH = { @CTAP_filter_data};
stepSet(i).id = [num2str(i) '_filter'];
stepSet(i).srcID = '';
```

It can be seen that the pipeline is specified as a struct array where each element corresponds to one step set. Each such element contains analysis steps as a cell array of function handles in field `.funH`. Field `.id` is used as a unique identifier for each step set e.g. when storing the intermediate results on disk. Field `.srcID` defines which step set is used as the source data for the step set at hand. Passing an empty string calls the default behaviour, which is to use the preceding step set in the struct array. This feature can be used to temporarily bypass the predefined step set order e.g. for debugging purposes.

Each step set saves the processed EEG by default. However for _expert users_, field `.save` can be set to false, e.g. to isolate some processing steps which do not change the underlying data but only calculate something. In subsequent steps, the pipeline looper will then try to load data from the most recent step set for which `.save` is true. Therefore `.save` must be true for some step before the pipe can make any progress in preprocessing. Thus it is not recommended to use this functionality unless strongly warranted.

## Configuration parameter specification
The specified pipe must also be given a parameter configuration, for the whole pipe, and for each analysis function. Default parameters are provided for most cases, but it is optimal to fine tune the behaviour by selecting own parameters. Parameters are passed to functions from a struct. It is usually practical to store the struct in a separate m-file.
A typical minimal contents of this file might be:

```
function [Cfg, FP] = cfg_minimal(dataRoot, branchID)

%% Analysis output (data, quality control) storage location
Cfg.env.paths.analysisRoot = fullfile(dataRoot,'ctap',branchID);

%% Channel specifications
Cfg.eeg.chanlocs = fullfile(dataRoot,'channel_locations_acticap_32.ced');
Cfg.eeg.reference = {'TP10' 'TP9'}; % EEG reference channels to use

%% Configure analysis functions

% Load data
FP.load_data = struct('type', 'neurone');

% Amplitude thresholding from continuous data (bad segments)
FP.detect_bad_segments = struct('amplitudeTh', [-100, 100]); %in muV
```

The file contains a function that takes in a path (`dataRoot`) and an identification string (`branchID`) and outputs general configurations (`Cfg`) as well as analysis function parameters (`FP`). The input `dataRoot` specifies a path where the all output of CTAP should be stored. The `branchID` string is used to separate analysis branches from each other. The `Cfg.` fields specified above are obligatory and should always be specified for CTAP to work. The function parameter struct `FP` contains function names as fields and parameter specifications below each function name.  Matching FP field names to CTAP functions are made using the function name i.e. each field `FP.<function name>` should have a counterpart `CTAP\_<function name>()` in the pipe specified. Tunable parameters are the variable input arguments of the `CTAP\_*()` function (see documentation in the functions themselves).

For _expert users_, _n_ multiple parameters can be specified for a single function, which is then called _n_ times in the pipe. For example, `CTAP_detect_bad_comps()` might be required twice, once for blink detection and once for abnormal spectrum of the component. Passing a cell array creates the required multi-row struct, thus the relevant parameter specification is:
```
% Detect bad ICA components
out.detect_bad_comps = struct('method', {'blink_template' 'abnormal_spectra'});
```

If additional parameters are required for each method, they may specified in a similar way, even if they do not apply to each method: the extra parameter is simply ignored during execution of the method it does not relate to. For example (here cmpSpcMethod specifies the method to compute the spectrum for 'abnormal_spectra', and so should be in the same cell array order as the method it goes to):
```
% Detect bad ICA components
out.detect_bad_comps = struct(...
    'method', {'blink_template' 'abnormal_spectra'},...
    'cmpSpcMethod', {'' 'fft'});
```

## Data specification
Data is input to the pipe as a measurement configuration struct. This meta-data may be read from a fixed format spreadsheet file using:
```
read_measinfo_spreadsheet([path_to_spreadsheet])
```

Or it may be autogenerated from a directory of data files using 
```
read_measinfo_fromfiles([path_to_spreadsheet], [various], [filter], [arguments])
```

The former approach allows careful and extensive specification of the meta-data for each data file. The latter approach is faster. The measurement configuration struct is [fully documented elsewhere in the wiki](https://github.com/bwrc/ctap_dev/wiki/Measurement-config-format).

## Configuration Validation
The configuration struct and the parameter struct are checked, finalised and integrated by `cfg_ctap_functions()`. 

This function adds and makes various required sub-directories, such as defined in the next section. It checks that required fields are present, e.g. the reference channel location, and the stepSets sub-fields. It adds the specified parameters to the `Cfg.ctap` field, creating fields for every stepSet function, including empty fields if no parameter was set. It checks the validity of parameter assignments, including where a function was called multiple times, ensuring that enough parameter 'rows' exist for the number of function calls.

If only a single parameter row is specified but there are multiple calls to the function, then the same parameter is applied everywhere. A problem will only arise when there are _n_ multiple parameters, but there are not  _n_ calls to the function. In that case, no default assignment can be assumed and the pipe will not execute. 

`CTAP_pipeline_looper()` also runs some checks to ensure that file loading locations are well-specified in the case that the user has requested the latter part of a pipe, e.g. steps 2+ from a pipe.

# Structure of the CTAP framework
The figure below shows a conceptual map of the CTAP framework structure and functions.
![Concepts of CTAP](/images/CTAP_architecture_coggle.png)