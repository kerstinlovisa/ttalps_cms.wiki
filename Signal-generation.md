Found in `MC_sample_production`

# LHEproduction
using files `run_production.py`, `run_production.sh` and `run_production.sub`

### Arguments:
Input arguments for`run_production.sh` and `run_production.sub` (in order first to last) (as given in `run_production.sub`)
1. `process` = tta for signal
2. `part` = part (for filename)
3. `n_events` = number of events to generate
4. `alp_mass` mass of signal ALP [GeV]
5. `ctau_0` = 0 for default lifetime from model, otherwise = ctau [mm]
6. `output-option` = LHE for LHE output only, = ROOT to run Pythia and get the output as ROOT file, = BOTH for both the LHE and ROOT files

Example for creating ALP with mass 0.35 GeV and ctau 1e3 mm, with 10000 events and in LHE output:
![image](https://github.com/kerstinlovisa/ttalps_cms/assets/62760237/333737f4-8db1-4c7b-96b8-90b7ef12f38f)


Arguments in `run_production.py`:
* `username`
* `base_mg_card = "mg5_card_tta.dat"`
* `base_pythia_card = "pythia8_card.dat"`
* `base_param_card = "param_card.dat"`

# LHEtoNanoAOD
To run on lxplus, one of the steps fails on naf.

The base run-scripts are `submit_fullsim_noCopy_ttalp.sh`, `submit_fullsim_noCopy_ttalp.sub`.

### Arguments:
Input arguments to set in `submit_fullsim_noCopy_ttalp.sub` or include when running `submit_fullsim_noCopy_ttalp.sh` locally:

1. subpart for output name
2. part of LHE file (as given in input LHE file name)
3. ALP mass
4. Total number of events (as given in input name)
5. Events/job = number of events to run per job - the simulation will skip the first events for subpart*events/job
6. ctau as given in input name - or -1 if no ctau is specified

Arguments to set in `submit_fullsim_noCopy_ttalp.sh`:

* `input_dir`
* `output_dir`
* `save_allsteps` - if true all root files from all steps will be saved in `output_dir/{specified file directory}/`, if false only miniAOD and nanoAOD files are saved

## Set up to include displacedStandAloneMuons in NanoAOD:
First need to include Track.h in SimpleFlatTableProducerPlugins:

Using CMSSW_10_6_29 for the NanoAOD step: (all other CMSSW releases are set in the run script `submit_fullsim_noCopy_ttalp.sh` so we don't need to do anything ourselves for the other steps)
```
cmsrel CMSSW_10_6_29
cd CMSSW_10_6_29/src
cmsenv
```

Update `SimpleFlatTableProducerPlugins`:
```
git-cms-addpkg PhysicsTools/NanoAOD
cp ../../ttalps_cms/MC_sample_production/LHEtoNanoAOD/SimpleFlatTableProducerPlugins.cc PhysicsTools/NanoAOD/plugins
scram b –j
```
To replace the already existing file.

## Run one sample locally: 

`./submit_fullsim_noCopy_ttalp.sh {1. subpart} {2. part} {3. mass} {4. #events} {5. events/job} {6. ctau}`

Arguments as given above.

If no ctau was specified for the input put `{ctau}` = -1.

This will create a tmp directory to store all files from each step, but the directory is deleted when the last step is completed.

## Run one lhe file part on condor: 

Set values in submit_fullsim_noCopy_ttalp.sub, then

`condor_submit submit_fullsim_noCopy_ttalp.sub`

## Run more than one part of lhe files: 

`./submit_multiple_fullsim_ttalp.sh`

Which uses `submit_fullsim_noCopy_ttalp_template.sub`.

In `submit_multiple_fullsim_ttalp.sh`, make sure to specify the parameters:
* `masses` = vector with all mass values to run on
* `ctau` = lifetime (as given in the input filename eg. "1e3"), or -1 for no specified lifetime in input - might want to update to run over several ctaus instead (or also with) several masses
* `flavour`
* `nevents` as in input filename
* `eventsperjob` = #events per job
* `input_dir` = path to input LHE-files
* `output_dir` = path to store output

## Output files
The MiniAOD and NanoAOD files are saved by default in the directories
```
output_dir/UL_MiniAOD/{specified file directory}/
output_dir/UL_NanoAOD/{specified file directory}/
```

## Example:
Example for running on input LHE file with ALP mass 0.35 and ctau 1e3 mm, on part 3 with 10000 total events.

The input file name should be: `tta_mAlp-0p35GeV_ctau-1e3mm_nEvents-10000_part-3`

### Locally:

For running 1 job on input file part 3, with subpart number 7 and 1000 events/job:

```
./submit_fullsim_noCopy_ttalp.sh 7 3 0.35 10000 1000 1e3
```
This gives the output NanoAOD file: `tta_mAlp-0p35GeV_ctau-1e3mm_nEvents-10000_part-3_NanoAOD_7.root` with 1000 events. Meaning that the first 7*1000=7000 events in the input were skipped and the 1000 following events were running for this particular output file.

### Condor:
For running 100 jobs with subparts numbers 0-100 and 1000 events each:

![image](https://github.com/kerstinlovisa/ttalps_cms/assets/62760237/e11c71ad-86fb-470d-93a6-a5f17cc0d2b1)

And the output NanoAOD is given in `{specified output directory}/UL_NanoAOD/tta_mAlp-0p35GeV_ctau-1e3mm_nEvents-10000_part-3/` with files `tta_mAlp-0p35GeV_ctau-1e3mm_nEvents-10000_part-3_NanoAOD_{subpart}.root` with `{subpart}` = 0-99 with 1000 events each.

## Submit multiple LHE parts:
Example for running on input LHE file with ALP mass 0.35 and ctau 1e3 mm, on input files with part=0-99 with 10000 events each:

![image](https://github.com/kerstinlovisa/ttalps_cms/assets/62760237/76619fb4-6e20-41cd-8922-24599bb55422)

This is the top part of the code in `submit_multiple_fullsim_ttalp.sh`.