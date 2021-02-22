## Running SPEAQeasy

### On JHPCE

#### Getting the code
Normally the latest version should be pulled from GitHub somewhere on the cluster - I did it in my home directory:
```
git clone http://github.com/LieberInstitute/SPEAQeasy
```
The above will prompt for username/password since that repository is private. A better option, if you have the ssh-github authentication keys properly set up, is to use this instead:
```
git clone ssh://git@github.com/LieberInstitute/SPEAQeasy
```
If the above are inconvenient at this time, there is a recent working copy installed in this directory: 
```
/dcl02/lieber/ajaffe/gpertea/SPEAQeasy
```
#### JHPCE environment configuration

I found necessary to have the following `module use` command in the `~/.bashrc` file, otherwise various modules of the pipeline may fail due to the inability to load the specific LIBD modules:
```
if [[ $HOSTNAME == compute-* ]]; then
  module use /jhpce/shared/jhpce/modulefiles/libd
  module load conda_R/3.6.x
fi
```
Additionally at the time of this writing, the module `conda_R/3.6.x` is being used and the JHPCE user is expected to have the packages `jaffelab` and `BSgenome.Hsapiens.UCSC.hg38` in that version of R. Steps to prepare that before the first run:
* start a qrsh session and load the module:
```
qrsh
module load conda_R/3.6.x #should not be needed as `~/.bashrc` should already do that
```
* start R and install the required packages like this:
```
 BiocManager::install('limma')
 library('devtools')
 install_github('LieberInstitute/jaffelab')
 BiocManager::install('BSgenome.Hsapiens.UCSC.hg38')
```
For mouse data and using **mm10** annotation, the following packages must be installed:
```
 BiocManager::install('org.Mm.eg.db')
 BiocManager::install('BSgenome.Mmusculus.UCSC.mm10')
```

#### Preparing the input data
The pipeline only uses the initial working (starting) directory to create some log files, while the *real* working and output directories are specified in the main script that should be run (submitted with qsub as described below). This script should be a modified copy of the `run_pipeline_jhpce.sh` script which is included with the SPEAQeasy distribution. I made a slightly modified template from that, called `run_jhpce.sh` which streamlines (for me) the way I prefer to run it by placing the variables that should be modified at the top of the file and using a specific directory structure. 

The default mode of operation for `run_jhpce.sh` script is using the current working directory as both the input directory (so the samples.manifest file can be placed there) and the `./results` sub-directory will be created in there with the final output of the pipeline. The `wrk` sub-directory will be also created and used for temporary/intermediate data files, can be deleted after the pipeline finished running successfully.

So the steps are:

* choose a working directory (which will have the `results` subdirectory) and copy the script template in there:
```
cp /dcl02/lieber/ajaffe/gpertea/SPEAQeasy/run_jhpce.sh run.sh
```
* prepare the `samples.manifest` file in this same working directory (see below notes about easy creation of this file)
* edit the 'run.sh' file to specify the desired values for variables `STRAND`, `STYPE`, `REF` at the top of the file. 
* the run the pipeline (assuming you're on a JHPCE login node):
```
qsub -m ea -M your@email.address ./run.sh
```

The `samples.manifest` file should list all the input fastq files in a specific format, using their absolute paths. For paired reads I have a little script that creates such a file for all fastq.gz files found in multiple directories under a directory tree. This script can be found here:
```
/dcl02/lieber/ajaffe/gpertea/SPEAQeasy/ls2manifest.pl
```
The way to use this script with a bunch of `fastq.gz` files that may be into a multiple directories:
* cd into the parent directory containing the fastq.gz files to be processed 
* check that `ls */*.fastq.gz` (or similar) shows the samples as expected
* run the same ls command and pipe the input into the script, e.g.
```
ls `pwd -P`/*/*.fastq.gz | ls2manifest.pl > samples.manifest
```

If the job fails at some point (due to a grid failure, perhaps?) you can try resume the pipeline later by editing the `run.sh` script and setting the `RESUME` variable to 1 and resubmitting the script with the same qsub command as shown above.

### Running on srv05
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
