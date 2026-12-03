# Class 16: Analyzing sequencing data in the cloud
Tyler Takeshima TSN: 200166223

## Background

In this class we will learn how to analyze sequencing data in the cloud
using AWS (Amazon Web Services).

To start a new instance we visit https://awsed.ucsd.edu/ and followed
the instructions from class 15 (our last lab)

> Q1. Can I build and connect to a AWS instance?

The connection instructions from the AWS webpage:

    chmod 400 "bimm143_ttakeshima.pem"

    ssh -i "bimm143_ttakeshima.pem" ubuntu@ec2-184-35-230-152.us-west-2.compute.amazonaws.com

``` bash
KEY=~/Downloads/bimm143_ttakeshima.pem
SERVER=ubuntu@ec2-184-35-230-152.us-west-2.compute.amazonaws.com

echo $KEY $SERVER
```

    /c/Users/tytak/Downloads/bimm143_ttakeshima.pem ubuntu@ec2-184-35-230-152.us-west-2.compute.amazonaws.com

ssh -i \$KEY \$SERVER

First move or `cd` to where my keyfile is `cd ~/Downloads`

Check this `cd` worked with `pwd`: `pwd`

Then run the `ssh` connection command:
`ssh -i "bimm143_ttakeshima.pem" ubuntu@ec2-184-35-230-152.us-west-2.compute.amazonaws.com`

> Q2. Can we transfer a file from our new AWS computer back to my
> laptop?

In a new terminal on my laptop, I will:

First move or `cd` to where my keyfile is `cd ~/Downloads`

Check this `cd` worked with `pwd`: `pwd`

Then run the `scp` connection command:
`scp -i $KEY $SERVER:remote_file local_file`

`scp -i "bimm143_ttakeshima.pem" ubuntu@ec2-184-35-230-152.us-west-2.compute.amazonaws.com:test.md .`

> Q3. Can I transfer a local file to my remote AWS instance?

Go to where the file is `cd ~/Downloads` Then check the file is there
with `ls` Now I can `scp` to the remote machine:

`scp -i $KEY local.md $SERVER:.`

`scp -i "bimm143_ttakeshima.pem" local.md ubuntu@ec2-184-35-230-152.us-west-2.compute.amazonaws.com:.`

> Q4. Can I transfer a local file to my remote AWS instance and name it
> `torture.md`?

`scp -i "bimm143_ttakeshima.pem" local.md ubuntu@ec2-184-35-230-152.us-west-2.compute.amazonaws.com:torture.md`

------------------------------------------------------------------------

\#GitHub CoPilot Play

``` r
# Make a vector x with 1:5
x <- 1:5

#Add 10 to x
x <- x + 10
```

Plot x

``` r
plot(x)
```

![](Class16_files/figure-commonmark/unnamed-chunk-3-1.png)

``` r
# q: what is definition of variance?
```

q: what is definition of variance? variance is a statistical measure
that represents the degree of spread or dispersion of a set of values.
It quantifies how much the values in a dataset differ from the mean
(average) of the dataset.

## Practice: Calculate GC content with Copilot.

> Q. Write an R function called `gc_content()` with the help of GitHub
> Copilot.

First make a test nucleotide sequence where I know what the answer
should be?

``` r
s1 <- "ATGC"
```

Now we can calculate the GC content of this sequence. The GC content is
the percentage of nucleotides in a DNA sequence that are either guanine
(G) or cytosine (C).

``` r
gc_content <- function(sequence) {
  # Convert the sequence to uppercase to ensure consistency
  sequence <- toupper(sequence)
  
  # Count the number of G and C nucleotides
  g_count <- sum(strsplit(sequence, "")[[1]] == "G")
  c_count <- sum(strsplit(sequence, "")[[1]] == "C")
  
  # Calculate the total length of the sequence
  total_length <- nchar(sequence)
  
  # Calculate GC content as a percentage
  gc_percentage <- ((g_count + c_count) / total_length) * 100
  
  # Return the GC content percentage
  return(paste0("GC content: ", round(gc_percentage, 2), "%"))
}
```

Test our function with the test sequence:

``` r
gc_content(s1)
```

    [1] "GC content: 50%"

Test on a longer sequence `s2` that is 30 characters long and has a
known GC content of 50%:

``` r
s2 <- "ATGCATGCATGCATGCATGCATGCATGC"
nchar(s2)
```

    [1] 28

``` r
gc_content(s2)
```

    [1] "GC content: 50%"
