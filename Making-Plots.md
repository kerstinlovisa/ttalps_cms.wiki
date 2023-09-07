# Description of creating plots

For plots there should be a config-file with all information and settings needed for plotting.

Using ttAlps for description:

Run as:
`ttalps_plotter.py ttalps_plotter_config.py`

## Plot config
Look at `ttalps_plotter_config.py` in `standalone_scripts` for reference of names in the config file which is used on the plotting script.

In `files` specify the key name - which should be given the same for other parameters, and the filename and "signal" for signal or "background" for background. This is because signal and background are treated differently in the plotting.

Here we can also include another option "data" - and in `ttalps_plotter.py` this is given in `file_type`

## Plotter
We have maps given as
* `signal_hists`, `signal_legends`
* `signal_eff_hists`, `signal_eff_legends`
* `background_hists`, `background_legends`
* `background_eff_hists`, `background_eff_legends`

All are created with the function `getStackandLegendDicts` with the different inputs for file_type ("signal" or "background") and if it's for efficiency (False as default).

Here we could also add `data_hists`, `data_legends`.

addHistsToStacks will add specified histograms in the config to the created maps. It return the boolean `backgrounds_included` if any background hists were added to the background stacks - this is to kwow if we need to know if we should do the first plot layout setup on the background stacks of signal stack.

`drawStacks` will draw the background and signal stacks together. efficiency=False by default, if True the created efficiency stacks will be drawn.