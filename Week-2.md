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