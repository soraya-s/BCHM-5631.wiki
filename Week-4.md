## download all the fastqs!
1. make sure my .gitignore includes `*.gz`
2. make a directory (inside git repository directory" for `fastq`
3. have a file with just one column that is all the urls
4. open a screen: `$ screen`
5. `cd fastq`
6. `wget -i ../LEF1_fastq_urls.txt` the `..` refers to the directory above
7. to leave the screen: control a d
8. `screen list` gives name of screen, first 4 numbers are reference
9. `screen -r [1234]` reattaches me to screen

## move files
use `mv [filename] <destination>`

for example: `mv test.txt .` puts `test.txt` into current directory

### LEF1 and associated controls fastq.gzs downloaded on 2/3/2020 