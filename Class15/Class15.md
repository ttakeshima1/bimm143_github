# Class 15: Unix & AWS
Tyler Takeshima TSN: 200166223

Nano is a simple text editor. Some key UNIX commands include

- pwd: Print Working Dir (where are we)
- cd: Change Directory (move around)
- ls: List files in current Dir
- mkdir: Make a new Dir (new folder)
- less: Pager to read txt files
- rm: ReMove, i.e. delete BE CAREFULL!!!

> Q. Can you list out all PDF files in your Downloads?

ls ~/Downloads/\*.pdf

> Q. Can I create a new dir in my ~/Downloads dir called pdfs

mkdir ~/Downloads/pdfs

> Q. Can I move all my Downloads pdf files to my new pdfs dir (i.e. tidy
> up all my PDF files…)

mv ~/Downloads/\*.pdf ~/Downloads/pdfs/.

Change the permissions on our AWS keyfile:

chmod 400 “~/Downloads/bimm143_ttakeshima.pem”

# Save the keyfile to a shell variable \$KEY

KEY=“/c/Users/tytak/Downloads/bimm143_ttakeshima.pem”
SERVER=“ubuntu@ec2-35-88-220-203.us-west-2.compute.amazonaws.com”

# Connect to remote machine

ssh -i \$KEY \$SERVER

> Q1. What does the star character accomplish in gunzip \*.faa.gz
> command here? Ask Barry, or your class neighbor, if you are not sure!

Star character acts as a wild card, matches anything ending with
“.faa.gz” for example.

> Q2. How many sequences are in this mouse.1.protein.faa file? Hint: Try
> using grep to figure this out…

There are 57055 sequences that are in mouse.1.protein.faa

scp -i \$KEY \$SERVER:/home/ubuntu/work/mm-second.x.zebrafish.tsv .

> Q3. What happens if you run the above head command without the \>
> mm-first.fa part?

Running head -11 mouse.1.protein.faa without \> prints the first 11
lines to your terminal instead of saving them

> Q4. What happens if you were to use two ‘\>’ symbols (i.e. \>\>
> mm-first.fa)?

The \>\> operator double angle brackets appends to existing file instead
of overwriting

> Q5. How would you determine how many sequences are in the mm-second.fa
> file?

Run grep -c “\>” mm-second.fa creates around 80 sequences

> Q6. From reading your results into R how many alignments did we
> generate statistics for in total?

We generated 52447 alignments

``` r
res <- read.delim("mm-second.x.zebrafish.tsv" , header=FALSE)

# Set the colnames
colnames(res) <- c("qseqid", "sseqid", "pident",
                   "length", "mismatch", "gapopen",
                   "qstart", "qend", "sstart",
                   "send", "evalue", "bitscore")
nrow(res)
```

    [1] 52447

> Q7. Using the ggplot2 package make a histogram of the bitscore values.
> What do you notice here? Recall that larger bitscores are better. What
> are the 6 number summary statistics of these bitscore values?

Distribution is right skewed, most low scores have small tail. The
summary(res\$bitscore) provide 6 number summary which is Min 26.2, 1st
Qu. 184, median 225, mean 223, 3rd Quartile 266, and max 897.

``` r
library(ggplot2)
```

    Warning: package 'ggplot2' was built under R version 4.6.1

``` r
ggplot(res, aes(x = bitscore)) + geom_histogram(bins = 30) +
  theme_bw()
```

![](Class15_files/figure-commonmark/unnamed-chunk-2-1.png)

``` r
  summary(res$bitscore)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
       26.2   184.0   225.0   223.3   266.0   897.0 

> Q8. From a new plot determine if there is a straightforward
> relationship between percent identity (pident) and bitscore (bitscore)
> for the alignments we generated (i.e. a plot of pident vs bitscore)?

The bitscores somewhat related to the pident as they take the percent
identity and also length of alignment into account. Percent identity
alone has weak correlation because it depends on both.

> Q9. Finally, generate the following plot with associated trend line?

``` r
ggplot(res, aes(x = pident * length, y = bitscore)) + geom_point(alpha = 0.4) + geom_smooth(method = "lm", color = "red") + theme_bw()
```

    `geom_smooth()` using formula = 'y ~ x'

![](Class15_files/figure-commonmark/unnamed-chunk-3-1.png)

> Q10. Can you generate a similar plot with -log(evalue) on the y-axis?
> Why do we typically work with -log values in this case? Note that an
> E-value of exactly 0 gives Inf here, so those points will be dropped
> from your plot.

``` r
ggplot(res, aes(x = pident * length, y = -log(evalue))) + geom_point(alpha = 0.4) + geom_smooth(method = "lm", color = "red") + theme_bw()
```

    `geom_smooth()` using formula = 'y ~ x'

    Warning: Removed 284 rows containing non-finite outside the scale range
    (`stat_smooth()`).

![](Class15_files/figure-commonmark/unnamed-chunk-4-1.png)
