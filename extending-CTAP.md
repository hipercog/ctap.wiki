# How to extend CTAP functionality

This page describes how to write new `CTAP_*()` and `ctapeeg_*()` functions, or add functionality to existing functions. The user should of course refer to the provided templates and existing functions, but the most efficient way to proceed is probably to use the pipeline under varying settings to become familiar with the way it works.

## New `CTAP_*()` functions
The template for new `CTAP_*()` functions is `CTAP_template_function()`, in the `/templates` directory. An abridged version is shown below, with only the most relevant lines of code for discussion. As we see the structure is very simple. Conceptually, a core function is defined, which may require some arguments. These arguments are defined in the Cfg struct by the user, and extracted in the first few lines, overriding any locally-set defaults.
The core function should return the full list of arguments used which then updates the Cfg struct for reference. The outcome should be logged, and an entry made to the `EEG.CTAP.history` struct.
```
function [EEG, Cfg] = CTAP_template_function(EEG, Cfg)

%% create Arg and assign any defaults to be chosen at the CTAP_ level
Arg = struct(); %set local defaults if required
Arg = joinstruct(Arg, Cfg.ctap.template_function); %override with user params

%% CORE Call the desired core function, deal with the output.
[EEG, Arg, result] = default_core_function(EEG, Arg);

%% ERROR/REPORT
Cfg.ctap.template_function = Arg;
%log outcome to console and to log file
msg = myReport(sprintf('Describe results. Refer to args %s, %s.',...
    Arg.arg1, Arg.arg2), Cfg.env.logFile);
%create an entry to the history struct, with 
%   1. informative message, 
%   2. function filename
%   3. %the complete parameter set from the function call, for reference
EEG.CTAP.history(end+1) = create_CTAP_history_entry(msg, mfilename, Arg);

%% MISC Miscellaneous additional actions following core function success
```

## Extending `CTAP_*()` functions



## New `ctapeeg_*()` functions


## Extending `ctapeeg_*()` functions
