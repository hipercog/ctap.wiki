# Structure of the CTAP framework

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
