#### how to check that the file I downloaded is the same as what was online? (integrity)
```
$ echo "some text" > file.txt
$ cat file.txt
some text
$ shasum file.txt
a5c341bec5c89ed16758435069e3124b3685ad93  file.txt 
$ shasum file.txt
46ccbdc251add476a2c12024d0a61332de699ec4  file.txt
$ echo "sometext" >file2.txt
$ cat file2.txt
sometext
$ shasum file2.txt
46ccbdc251add476a2c12024d0a61332de699ec4  file2.txt

$ md5sum file.txt
ee321721ddf85e01b4cff48b4fee3c08  file.txt
$ md5sum file2.txt
ee321721ddf85e01b4cff48b4fee3c08  file2.txt

```
#### downloading encode urls

```
$ wget https://www.encodeproject.org/files/ENCFF029HOW/@@download/ENCFF029HOW.fastq.gz
```

#### .gz files are zipped
one way to unzip is `zcat`
fastest to `zcat file.fastq.gz | head `

### writing scripts
```
cat "file".sh
#!/bin/bash
```
`.sh` means shell script

check permissions `ls -lah`
1. r = read
2. w = write
3. x = execute

the order is me // something // the world

`chmod` change mode
`chmod u+x 'file_to_change.sh`

#### to write (in shell)
`nano make_samplesheet.sh` > opens a new window to make script. 

first line is bin bash
to exit: cntl-x, save? Y, enter
#### to run
`./make_samplesheet.sh`

### make sample sheet based on user data
```
#!/bin/bash

#ask user for their transcription factor
echo which TF is cool today?

#save user input as variable
read tfvar

mkdir -p $tfvar
cd  $tfvar

#pull out all lines that match tfvar
#NB the absolute file path!
grep -e $tfvar /mnt/c/Users/sheha/Documents/BCHM_5631/metadata.tsv > $tfvar.txt

#pull out only columns I want & label them
#awk -F "\t" '{OFS = "\t"}{print "file accession" $1, "experiment accession" $4, "bio replicate number" $31, "paired with column" $37, "md5sum" $41, \
#"file download url" $43, "controlled_by" $47}' $tfvar.txt > slim.txt

awk -F "\t" '{OFS = "\t"}{print $1, $4, $31, $37, $41, $43, $47}' $tfvar.txt > slim.txt

#make file with just URLs
awk -F "\t" '{OFS = "\t"}{print $43}' $tfvar.txt > urls.txt
```

## make url for all TFs
`awk -F "\t" '{print $19}' metadata.tsv | uniq | head `

`$ awk -F "\t" '{print $19}' metadata.tsv | uniq | wc -l `                                                       
253                                                                                                                                                                         

`$ awk -F "\t" '{print $19}' metadata.tsv | uniq | tail -n 252 | head ` 

```
#!/bin/bash                                                                                                                                                                                                                                                                                                                                             ##pull out unique TFs, no header                                                                                                                                            #NB the absolute file name                                                                                                                                                                                                                                                                                                                              awk -F "\t" '{print $19}' /mnt/c/Users/sheha/Documents/BCHM_5631/metadata.tsv | uniq | tail -n 252 > TF_list.txt                                                            num_TFs=$( cat TF_list.txt)                                                                                                                                                                                                                                                                                                                             #echo $num_TFs | head                                                                                                                                                                                                                                                                                                                                   ### trying to make this generalizable for all datasets, not there though...                                                                                                 #num_cols=$( cat TF_list.txt | wc -l)                                                                                                                                       #num_TFs="$(($num_cols - 1))"                                                                                                                                                                                                                                                                                                                           mkdir -p URLS                                                                                                                                                               cd URLS                                                                                                                                                                                                                                                                                                                                                 for i in ${num_TFs}                                                                                                                                                         do                                                                                                                                                                                  #echo $i                                                                                                                                                                    grep -e ${i} /mnt/c/Users/sheha/Documents/BCHM_5631/metadata.tsv | awk -F "\t" '{OFS = "\t"}{print $43}' > ${i}_urls.txt                                            done        

```                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     