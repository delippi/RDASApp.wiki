# Running FV3-JEDI ctest and setting up an experiment
### Currently supported platforms
* NOAA RDHPCS Hera
* NOAA RDHPCS Orion (needs tested; some applications won't work such as the python visualization step)

### Clone and build RDASApp
Follow the instruction at:
https://github.com/NOAA-EMC/RDASApp/wiki/Clone-and-Build-RDASapp

This usually takes about an hour on hera.

### Run ctest
```
export SLURM_ACCOUNT=$account # for tcsh use: setenv SLURM_ACCOUNT $account
cd RDASApp/build
ctest -R rrfs_fv3jedi_hyb_2022052619
```
Where `$account` is the slurm resource account (e.g., `fv3-cam`, `da-cpu`, etc.).

### Getting test case data
When you build using the `-r` option, it will copy the staged RRFS JEDI data to the following paths:
```
RDASApp/bundle/rrfs-test/rundir-rrfs_fv3jedi_hyb_2022052619 # when DYCORE=FV3
RDASApp/bundle/rrfs-test/rundir-rrfs_mpasjedi_2022052619_Ens3Dvar # when DYCORE=MPAS
```
There is an easy to use script to set up your experiment from the ctest data:
```
cd RDASApp/rrfs-test/scripts
bash ./setup_experiment.sh # edit USER INPUT block before running.
```
But make sure that you edit the USER INPUT block of the script.

### Running your own experiments with the ctest case
In your newly created experimental directory, you will have a run script `run_fv3jedi_${platform}.sh`
```
sbatch run_fv3jedi_${platform}.sh $inputYaml
tail -f jedi.log
```
here `$platform` is one of the supported options: `orion` or `hera` and `$inputYaml` is a yaml like the one provided in the test case `rrfs_fv3jedi_hyb_2022052619.yaml` or `Data/yamls/msonet_singleob_airTemperature.yaml`.

### Visualizing JEDI results
A simple python script was created for demonstration purposes to visualize the single ob output. You can use this as a guide for visualizing your own results.
```
cd rundir-rrfs_fv3jedi_hyb_2022052619
source envpy
python jedi-increment.py
```