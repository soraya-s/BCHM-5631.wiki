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
$ which grep                                                                                                                                                       alias grep='grep --color=auto'                                                                                                                                                      /usr/bin/grep 
```

moving nextflow to bin directory (it is good for things I use a lot to put them into a bin directory)
```
$ cd /Users/sosh9992/                                                                                                                                              $ ls | grep bin                                                                                                                                                    $ mkdir bin                                                                                                                                                        $ ls | grep bin                                                                                                                                                    bin                                                                                                                                                                         $ mv nextflow bin/. 
```
make new path directory for nextflow: `PATH=$PATH:~/bin` `~` = home dir

NB: this is only good for current session. to make it available all the time:

### fun stuff
`ls -lt` shows changes today
