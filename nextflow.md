https://www.nextflow.io/

scroll down to setup options, run it in fiji `/Users/sosh9992`

`curl` transfers files from a link, pipes it to `bash` which runs it
```
curl -s https://get.nextflow.io | bash
```
the nextflow scripts are usually `main.nf`

### to make nextflow accessible from anywhere
`$PATH` shows all the different places commands are

```
$ which grep
alias grep='grep --color=auto'
/usr/bin/grep 
```

moving nextflow to bin directory (it is good for things I use a lot to put them into a bin directory)
```
$ cd /Users/sosh9992/
$ ls | grep bin
$ mkdir bin
$ ls | grep bin
bin
$ mv nextflow bin/. 
```
make new path directory for nextflow: `PATH=$PATH:~/bin` `~` = home dir

NB: this is only good for current session. to make it available all the time:

### fun stuff
`ls -lt` shows changes today

## Containers
`module avail` gives list of all the fun stuff installed; `(D)` is default loaded

to load new software: `module load singularity`

make sure that I'm in `/scratch/Shares/public/singularity`

`sudo` = super user; makes you run as admin; fiji will look pissed if I do that

can run stuff with `$ singularity shell <file.img>`

to look at how container was built: `cat /.singularity.d/Singularity`

to run a specific command without explicitly entering the container: `$ singularity exec multiqc-1.7.img multiqc --help `

## to get ready to run nextflow
* get the `.bed` file code from the class code git (click on Raw, copy and paste raw code into Atom, then change the text type (at the bottom) to `LF`, then save it with the same name
* get `run.sh`, same deal as above
* get `nextflow.connfig`, update email to my email and change file path for design file
* make sure all the `fastq.gz` files are downloaded and md5sum checked
* design file: start counting replicates from 1
* remove urls
* fastq column: add `fastq/` so that it points to the right place
* check that controls have unique pointers.

## run nextflow
`$ sbatch run.sh`

to check that it's going: `$ squeue -u sosh9992`

## what nextflow does (what's in the pipeline)

