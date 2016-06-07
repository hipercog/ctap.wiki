# How to extend CTAP functionality

This page describes how to write new `CTAP_*()`, `ctapeeg_*()` functions, or add functionality to existing functions. The user should of course refer to the provided templates and existing functions, but the most efficient way to proceed is probably to use the pipeline under varying settings to become familiar with the way it works.

## CTAP_*() functions
```
function [EEG, Cfg] = CTAP_template_function(EEG, Cfg)

%% create Arg and assign any defaults to be chosen at the CTAP_ level
Arg = joinstruct(Arg, Cfg.ctap.template_function);%override with user params

%% CORE Call the desired core function, deal with the output.
[EEG, Arg, result] = default_core_function(EEG, Arg);

%% ERROR/REPORT
Cfg.ctap.template_function = Arg;
%log outcome to console and to log file
msg = myReport(sprintf('Informative message refers to args %s, %s.',...
    Arg.arg1, Arg.arg2), Cfg.env.logFile);
%create an entry to the history struct, with 
%   1. informative message, 
%   2. function filename
%   3. %the complete parameter set from the function call, for reference
EEG.CTAP.history(end+1) = create_CTAP_history_entry(msg, mfilename, Arg);

%% MISC Miscellaneous additional actions following core function success
```
