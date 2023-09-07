# Description of creating histograms

The histogramming should be set up such a way that you should able to only change the config-file when deciding on including/excluding histograms.

## Histogrammer example
run as `./histogrammer config/examples/histogrammer_config.py`

## Config-file
In the config-file histograms the histograms should be categorized depending on how the input is obtained:
* `defaultHistParams` are all histograms which are included by default in the input file (eg. collection Event and variable nMuon should be present by default)
* `ttalpsHistParams` (for ttalps) as an example will contain custom variables for ttalps, which are not included in the input .root-file. (eg. leading_pt is not in the input but TTAlpsHistogramsFiller have a function to get this variable and fill it)
* if you add a custom HistParams make sure that it is also passed to histParams in the config file so that the histograms are included properly 

## HistogramsHandler
The HistogramsHandler will read all values from histParams in the config and setup all histograms (title, bins, min and max values) - currently all histograms are assumed to be 1D and included in histograms1D. The 

## HistogramsFiller
In HistogramsFiller (or TTAlpsHistogramsFiller) the defaultHistVariables and any customHistVariables (must be specified in constructor) will be included which contain
* `histName` as key = name of histogram in output root-file
* `variableLocation` = a vector of strings where 
  * `variableLocation[0]` = collection name (eg. "Event")
  * `variableLocation[1]` = variable name (eg. "pt")

The function `FillDefaultVariables` takes all values specified in `defaultHistParams` and fills all given histograms. 

## custom HistogramsFiller

Example in TTAlpsHistogramsFiller:

`FillCustomTTAlpsVariables` takes all values specified in `ttalpsHistParams` and and based on the variable name it will call the corresponding Fill-function to fill that histogram.

## CutFlow histogram
The function `FillCutFlow` gets the cutflow from the input cutFlowManager and creates a histogram and fills each bin with the number of events and name for each cutflow. The cutflow histogram will not be included in the histogramHandler `histograms1D` before, but is added when this function us called.