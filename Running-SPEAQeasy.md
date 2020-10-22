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
If any of the above fails or are inconvenient, I have a recent copy installed in this directory: 
```
/dcl02/lieber/ajaffe/gpertea/SPEAQeasy
```
#### JHPCE environment configuration

I found necessary to have the following `module use` command in the `~/.bashrc` file, otherwise various modules of the pipeline may fail due to the inability to load the specific LIBD modules:
```
if [[ $HOSTNAME == compute-* ]]; then
  module use /jhpce/shared/jhpce/modulefiles/libd  
fi
```
#### Preparing the input data
The pipeline only uses the initial working (starting) directory to create some log files, while the *real* working and output directories are specified in the main script that should be run (submitted with qsub as described below). This script should be a modified copy of the `run_pipeline_jhpce.sh` script which is included with the SPEAQeasy distribution. I made a slightly modified template from that called `run_pipeline.sh` which streamlines (for me) the way I prefer to run it, by placing the variables that should be modified at the top of the file and using a specific directory structure (the working and results directories share the same parent directory in the `$OUTDIR` variable). 

Pick a clean start directory (where the main log files are going to be created) and copy the script template in there:
```
cp /dcl02/lieber/ajaffe/gpertea/SPEAQeasy/run_pipeline.sh run.sh
```
Now edit the 'run.sh' file to specify the base output directory for the results and the working/temporary files (that's the `$OUTDIR` variable). The input directory (`$INDIR`) must be the directory containing the `samples.manifest` file, and it can even be the current working directory if you prefer, so it can be set to $PWD.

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
* copy the newly created `samples.manifest` file into the directory in `$INDIR`

After making sure that the `run.sh` script has all the configuration variables in place, run the pipeline like this (assuming you're on a JHPCE login node):
```
qsub -m ea -M your@email.address run.sh
```
```
 
