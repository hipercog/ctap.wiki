# Structure of QC output

First, recall the folder structure [described here](https://github.com/bwrc/ctap_dev/wiki/CTAP-usage#ctap-output-folder-structure).


1. How was it configured? Check the pipe, see what was done:

    * check the EEG.CTAP.history structure from any EEG file by running:

        `>>[msg, fun, args] = check_ctap_hist({eeg_file_abspath_and_name})`

    * check the main log file(s) (there may be several if pipe was interrupted), at:

        `./logs/runlog_YYYYMMDDTHHMMSS`

2. Any bad dimensions? Sanity check, count the badness detected (thresholds below are arbitrary), by checking 

    * `.logs/all_rejections.txt`

        * Bad channels > 10%

        * Bad segments > 10%

        * Bad epochs > 10%

        * Bad components > 20%

3. If any dimensions were bad (or even if not), check plots of badness:

    * bad channels [(see example below)](https://github.com/bwrc/ctap_dev/wiki/Quality-Control-output-checks#bad-channels)

        `./quality_control/CTAP_reject_data/setX_funY-badchans/`

    * bad segments [(see example below)](https://github.com/bwrc/ctap_dev/wiki/Quality-Control-output-checks#bad-segments)

        `./quality_control/CTAP_reject_data/setX_funY-badsegev/`

    * bad epochs [*no output available - COMING SOON*]

    * bad components [(see example below)](https://github.com/bwrc/ctap_dev/wiki/Quality-Control-output-checks#bad-components)

        `./quality_control/CTAP_detect_bad_comps/setX_funY/`
        (check here for scalpmap contact sheets)

        `./quality_control/CTAP_reject_data/setX_funY-badcomps/`
        (check here for topoplot, ERSP, & spectra)

4. Any Improvement? Comparison checks, see figures for:

    * Filtering [(see example below)](https://github.com/bwrc/ctap_dev/wiki/Quality-Control-output-checks#filtering):

        `./quality_control/CTAP_filter_data/setX_funY/`

    * Blinks [(see example below)](https://github.com/bwrc/ctap_dev/wiki/Quality-Control-output-checks#blink-detection):

        `./quality_control/CTAP_reject_data/setX_funY/`

    * Histograms, compare between two ‘peeks’ at beginning and end [*EXAMPLE COMING SOON*]

        `./quality_control/CTAP_peek_data/set[first]_funY/`

        `./quality_control/CTAP_peek_data/set[last]_funY/`

    * Raw data, compare between two ‘peeks’ at beginning and end [(see example below)](https://github.com/bwrc/ctap_dev/wiki/Quality-Control-output-checks#raw-data-comparison):

        `./quality_control/CTAP_peek_data/set[first]_funY/`

        `./quality_control/CTAP_peek_data/set[last]_funY/`

5. Final data is good? Sanity check 2, see raw data for ICs:

    `./quality_control/CTAP_peek_data/set[last]_funY/`

6. Extra quality information can be calculated from statistics of the channels, e.g. search for outliers:

    `./logs/peek_stats_log.txt`

# Examples of QC output

## Bad channels

[![Bad channels](images/QC_badchans.png "Click to enlarge")](images/QC_badchans.png)
***Figure 1. A clearly dead channel (low variance) is highlighted.***

## Bad segments

[![Bad segments](images/QC_badseg.png "Click to enlarge")](images/QC_badseg.png)
***Figure 2. A segment with major high-frequency noise is highlighted.***

## Bad components

[![Bad components](images/QC_badcomp.png "Click to enlarge")](images/QC_badcomp.png)
***Figure 3. A component selected by the blink detection algorithm (detailed in the CTAP publication).***

## Filtering

[![Filtering](images/QC_filtering.png "Click to enlarge")](images/QC_filtering.png)
***Figure 4. Spectra of the data before and after filtering.***

## Blink detection

[![Blink detection](images/QC_blinkERP.png "Click to enlarge")](images/QC_blinkERP.png)
***Figure 5. ERPs of blink contaminated data before and after cleaning by component removal.***


## Raw data comparison

If `CTAP_peek_data()` is called twice, before and after some artefact removal operations, then the output can be compared to assess the efficacy of the artefact removal operations. This is illustrated below in Figs 6 & 7.

[![Early raw data](images/QC_1st_rawEEG_peek1_chs-1-30.png "Click to enlarge")](images/QC_1st_rawEEG_peek1_chs-1-30.png)
***Figure 6. A 'peek' at raw data early in the pipeline.***

[![Later raw data](images/QC_2nd_rawEEG_peek1_chs-1-30.png "Click to enlarge")](images/QC_2nd_rawEEG_peek1_chs-1-30.png)
***Figure 7. A 'peek' at raw data after some artefact removal operations in the pipeline.***
