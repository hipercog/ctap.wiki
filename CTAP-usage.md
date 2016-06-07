# Examples of how to use CTAP


The core function for pipe processing is designed to use functions named `CTAP_*()`, as these are defined to have a fixed interface. They take two arguments: data (`EEG`) and configuration struct (`Cfg`); and they return the same after any operations.

For _expert users_, ctapeeg functions can also be called from the pipe, but they don't use same interface so don't give back the `Cfg`. In fact, any function can be used, if it accepts the interface: `[i_EEG, i_Cfg_tmp] = stepSets(i). funH{k}(i_EEG, fun_varargs{:});`


## Structure of the CTAP framework
The figure below shows an informal conceptual map of the CTAP framework structure and usage.
![Concepts of CTAP](/images/CTAP_architecture_coggle.png)