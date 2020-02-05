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

