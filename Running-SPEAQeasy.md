## Running SPEAQeasy

### On JHPCE
I installed a customized instance of the SPEAQeasy pipeline in this directory:
```
/dcl02/lieber/ajaffe/gpertea/spqz/
```
This was pre-configured to use Gencode 25 and hg38 main chromosomes annotation. The `run.sh` template script found in there should be copied in the working directory where the `samples.manifest` file resides.


#### JHPCE environment configuration

In order to begin using this version of the pipeline, one has to first run the `setup_jhpce.sh` script there (only ONCE), in a `qrsh` session - because this version of the pipeline uses R 4.1.x so the user has to make sure the proper R packages are installed for that version of R. The way to do this (again, only ONCE, before the very first run of this pipeline):

1) `qrsh` - to get a session on a JHPCE compute node

2)  on any compute node, run: `/dcl02/lieber/ajaffe/gpertea/spqz/setup_jhpce.sh`

After that, exit the qrsh session and run the newer pipeline by preparing the working directory with the `samples.manifest` file and copying `/dcl02/lieber/ajaffe/gpertea/spqz/run.sh` in that directory, and edit that copy to make sure the main parameters there are matching the samples to be processed.

I also found it useful to have the following snippet in the `~/.bashrc` file on JHPCE, otherwise various modules of the pipeline may fail due to the inability to find essential programs/modules:
```
if [[ $HOSTNAME == compute-* ]]; then
  module use /jhpce/shared/jhpce/modulefiles/libd
  module load conda_R/4.1.x
fi
```
#### Preparing the input data and running the pipeline
I made a run script template `/dcl02/lieber/ajaffe/gpertea/spqz/run.sh` to be copied in the user working directory in order to launch the pipeline on JHPCE. This script has the variables that can be modified at the top of the file and uses a simplified directory structure for the output and temp-working directories - which are created in the current working directory.

The default mode of operation for `run.sh` is to use the current working directory as both the input directory (so the `samples.manifest` file must be placed there) and the output base directory, as a `./results` sub-directory will be created in there with the final output of the pipeline. The `wrk` sub-directory is also created and it is used for temporary/intermediate data files, and it can be deleted after the pipeline finished running successfully.

So the steps are:

* create/choose a working directory (which will have the `results` subdirectory) and copy the script template in there:
```
cp /dcl02/lieber/ajaffe/gpertea/spqz/run.sh .
```

* prepare the `samples.manifest` file in this same working directory (see below notes about easy creation of this file)
* edit the 'run.sh' file to specify the desired values for variables `STRAND`, `STYPE`, `REF` at the top of the file. 
* run the pipeline (assuming you're on a JHPCE login node):
```
qsub -m ea -M your@email.address ./run.sh
```
The `samples.manifest` file should list all the input fastq files in a specific format, using their absolute paths. For paired reads I have a little perl script that creates such a file for all fastq.gz files found in multiple directories under a directory tree. This script can be found here:
```
/dcl02/lieber/ajaffe/gpertea/spqz/ls2manifest.pl
```
The way to use this script with a bunch of `fastq.gz` files that may be into a multiple directories:
* cd into the parent directory containing the fastq.gz files to be processed 
* check that `ls */*.fastq.gz` (or similar) shows the samples as expected
* run the same ls command and pipe the input into the script, e.g.
```
ls `pwd -P`/*/*.fastq.gz | ls2manifest.pl > samples.manifest
```
The script expects a certain file naming scheme so it might fail if that naming scheme is not respected.


If the job fails at some point (due to a grid failure, perhaps?) you can try resume the pipeline later by editing the `run.sh` script and setting the `RESUME` variable to 1 and resubmitting the script with the same qsub command as shown above.




### Running on srv05 (obsolete - 2021)
A working installation is in /opt/SPEAQeasy/ which uses docker containers. There is also a **/opt/spqz** installation which does not use docker but runs the software directly and I recommend using this one instead, as the docker version will create some files owned by root. The protocol is similar with the above but a bit simplified, the suggested steps are:
* pick a working directory and make a copy of the main script: `cp /opt/spqz/run.sh .`
* the output directory (`results`) is going to be created in this working directory
* place the `samples.manifest` file in this working directory
* edit the local copy of `run.sh` and verify/update the values of these variables as needed: 
 `STRAND`, `STYPE`, `RESUME`, `REF` (and `BG` if needed)
* start the pipeline with `./run.sh &`

Also note that (quoting Nick) nextflow will run as many samples in parallel as it can given the available hardware resources, there is only a lower limit of 8 CPUs but otherwise the pipeline will process many samples in parallel by default.

### Brain swap check and adding phenotype data
This procedure is documented here: http://research.libd.org/SPEAQeasy-example/swap_speaqeasy.html
Adding phenotype data is at the bottom of that page. Basically it's about updating colData for the RSE object (after properly swapping the SAMPLE_IDs if needed).
