## Table browser on UCSC genome browser (>tools, >table browser) is great for getting files of any type (eg `bed` or `gtf`)

## R
`https://fiji-viz.colorado.edu/rstudio/`

* use `control enter` to run things
* `?hist` will pull up `hist` help
* [] chooses a point in a series
```
peak_sizes <- c(10, 80, 300)
peak_sizes[3]
```
* to repeat things: `rep(2,3)` repeats 2 three times
* `c` = concatenate; eg `rep(c(2,3),3)`
* adds to sequence: `peak_sizes <- c(peak_sizes, 45, 81, 108)`
* `peak_sizes[2:3] <- 4` changes positions 2 thru 3 to 4
* on right hand side in `environment` you can see what current variables and their values are.
* you can name vectors with `names()`
* `$` is so handy
* `"\n"` makes new line
* `nchar()` counts length of string


```{r}
this is how I take notes in R
```
## When R crashes
```
#problem solving steps for when R is crashing:
# ssh fiji-colorado.edu (in Ubuntu)
# top -u sosh9992
# kill <virt # >
```
OR

```
pkill -u sosh9991
```
will kill everything!


## Genomic Ranges
* custom R object for storing/performing operations on genomic ranges
* `rle()` is run length encoding: computes lengths and values of run of equal values
* turn it around `inverse_rle()`
* `Iranges` 

