# Class 7: Machine Learning 1
Tyler Takeshima 200166223

## Background

Today we will explore some core machine learning methods that are very
popular in bioinformatics. These include **clustering** and
**dimensionallity reduction**.

## K-means

The main function in “base R” for K-means clustering is called
`kmeans()`

Before we go too deep let’s make up some “simple” data that we can
cluster and know if we are getting good results or not. To do this we
can use the `rnorm()` function:

``` r
rnorm(10)
```

     [1] -0.940380602  0.639649516 -1.467410464  1.458052450 -0.541381105
     [6]  0.207347734  0.007767602  0.062902856 -1.160536342  1.084430160

``` r
hist(rnorm(100000))
```

![](Class07_Machine_Learning_files/figure-commonmark/unnamed-chunk-2-1.png)

Give me 30 points centered at -3 and a second set with a mean of +3

``` r
tmp <- c( rnorm(30, mean = -3), rnorm(30, mean = +3) )

x <- cbind(x = tmp, y = rev(tmp))
x
```

                   x          y
     [1,] -3.4313791  3.0723270
     [2,] -4.1558207  3.2706962
     [3,] -3.2161403  2.6721902
     [4,] -3.7360428  3.4453309
     [5,] -3.6086109  3.0225860
     [6,] -3.4561195  3.3582782
     [7,] -4.4741073  1.5948791
     [8,] -3.5154067  3.6248342
     [9,] -3.1365691  4.1604980
    [10,] -1.5933766  2.7086830
    [11,] -1.6891360  2.8026120
    [12,] -1.0750812  2.3319135
    [13,] -1.6970073  2.7131021
    [14,] -4.0478471  3.3921104
    [15,] -2.9255775  3.4364133
    [16,] -3.9351054  2.2214867
    [17,] -2.1560508  2.8143363
    [18,] -4.5910179  2.3970788
    [19,] -3.2190034  3.7415893
    [20,] -3.4125938  4.3236745
    [21,] -1.8852473  0.8910044
    [22,] -2.6944733  1.6379346
    [23,] -4.3080046  3.6296590
    [24,] -2.8462212  2.8552823
    [25,] -3.5856653  2.6487436
    [26,] -3.5653081  3.1899481
    [27,] -4.4907030  2.6783835
    [28,] -3.2809210  2.6322791
    [29,] -4.2131843  3.2783816
    [30,] -2.7520454  4.2019121
    [31,]  4.2019121 -2.7520454
    [32,]  3.2783816 -4.2131843
    [33,]  2.6322791 -3.2809210
    [34,]  2.6783835 -4.4907030
    [35,]  3.1899481 -3.5653081
    [36,]  2.6487436 -3.5856653
    [37,]  2.8552823 -2.8462212
    [38,]  3.6296590 -4.3080046
    [39,]  1.6379346 -2.6944733
    [40,]  0.8910044 -1.8852473
    [41,]  4.3236745 -3.4125938
    [42,]  3.7415893 -3.2190034
    [43,]  2.3970788 -4.5910179
    [44,]  2.8143363 -2.1560508
    [45,]  2.2214867 -3.9351054
    [46,]  3.4364133 -2.9255775
    [47,]  3.3921104 -4.0478471
    [48,]  2.7131021 -1.6970073
    [49,]  2.3319135 -1.0750812
    [50,]  2.8026120 -1.6891360
    [51,]  2.7086830 -1.5933766
    [52,]  4.1604980 -3.1365691
    [53,]  3.6248342 -3.5154067
    [54,]  1.5948791 -4.4741073
    [55,]  3.3582782 -3.4561195
    [56,]  3.0225860 -3.6086109
    [57,]  3.4453309 -3.7360428
    [58,]  2.6721902 -3.2161403
    [59,]  3.2706962 -4.1558207
    [60,]  3.0723270 -3.4313791

``` r
rev( letters[1:5] )
```

    [1] "e" "d" "c" "b" "a"

``` r
plot(x)
```

![](Class07_Machine_Learning_files/figure-commonmark/unnamed-chunk-5-1.png)

Now try `kmeans()` on this input data `x`

``` r
k <- kmeans(x, centers = 2)
k
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1 -3.223126  2.958272
    2  2.958272 -3.223126

    Clustering vector:
     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

    Within cluster sum of squares by cluster:
    [1] 42.87598 42.87598
     (between_SS / total_SS =  93.0 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

To get the results we can use `k$size` etc. to get each component
result:

> Q. How many points are in each cluster?

``` r
k$size
```

    [1] 30 30

> Q. What “component” of your results object details cluster membership?

``` r
k$cluster
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

> Q. What “component” of your results object details cluster centers?

``` r
k$centers
```

              x         y
    1 -3.223126  2.958272
    2  2.958272 -3.223126

> Q. Make a results figure of our data with points colored by cluster
> along with cluster centers?

``` r
plot(x, col = k$cluster)
points(k$centers, col = "blue", pch = 15)
```

![](Class07_Machine_Learning_files/figure-commonmark/unnamed-chunk-10-1.png)

> Q. Run kmeans again and cluster into 4 clusters producing a results
> figure with points colored by cluster and showing the cluster centers

``` r
knew <- kmeans(x, centers = 4)
knew
```

    K-means clustering with 4 clusters of sizes 23, 23, 7, 7

    Cluster means:
              x         y
    1  3.167329 -3.647974
    2 -3.647974  3.167329
    3 -1.827196  2.271369
    4  2.271369 -1.827196

    Clustering vector:
     [1] 2 2 2 2 2 2 2 2 2 3 3 3 3 2 2 2 3 2 2 2 3 3 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 4 4 1 1 1 4 1 1 1 4 4 4 4 1 1 1 1 1 1 1 1 1

    Within cluster sum of squares by cluster:
    [1] 15.982422 15.982422  4.793759  4.793759
     (between_SS / total_SS =  96.6 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

``` r
knew$cluster
```

     [1] 2 2 2 2 2 2 2 2 2 3 3 3 3 2 2 2 3 2 2 2 3 3 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 4 4 1 1 1 4 1 1 1 4 4 4 4 1 1 1 1 1 1 1 1 1

``` r
plot(x, col = knew$cluster)
points(knew$centers, col = "blue", pch = 15)
```

![](Class07_Machine_Learning_files/figure-commonmark/unnamed-chunk-13-1.png)

> **N.B.** You need to tell K-means the number of clusters (i.e. set
> `centers=2`)!!

One approach is to try different values for `centers` and then pick the
best one:

``` r
ans <- NULL

for(i in 1:10){
  #cat(i, "\n")
  km <- kmeans(x, centers = i)
  ans <- c(ans, km$tot.withinss)
}
```

``` r
plot(ans, typ = "o",
     xlab = "Number of clusters",
     ylab = "Total sum of Squares Distance")
```

![](Class07_Machine_Learning_files/figure-commonmark/unnamed-chunk-15-1.png)

## Hierarchical Clustering

The main function in “base” R for Hierarchical Clustering is called
`hclust()`

This function does not take your “raw” data for clustering. You must
first build a “distance matrix” from your data and pass this as input
for `hclust()`.

``` r
d <- dist(x)
hc <- hclust(d)
hc
```

    Call:
    hclust(d = d)

    Cluster method   : complete 
    Distance         : euclidean 
    Number of objects: 60 

``` r
plot(hc)
abline(h = 8, col = "red")
```

![](Class07_Machine_Learning_files/figure-commonmark/unnamed-chunk-17-1.png)

Once we have our `hclust` object (our “tree” or “cluster dendrogram”) we
can “cut” the tree to reveal the clustering pattern.

``` r
cutree(hc, h = 8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

You can use either `h=` or `k=` arguments to `cutree()`

``` r
cutree(hc, k = 4)
```

     [1] 1 1 1 1 1 1 1 1 1 2 2 2 2 1 1 1 2 1 1 1 2 2 1 1 1 1 1 1 1 1 3 3 3 3 3 3 3 3
    [39] 4 4 3 3 3 4 3 3 3 4 4 4 4 3 3 3 3 3 3 3 3 3

> Q. Make a plot of input data `x` with your clusters from `hclust()`
> (i.e colored by cluster membership from cutting the tree)?

``` r
cut <- cutree(hc, k = 8)
plot(x, col = cut)
```

![](Class07_Machine_Learning_files/figure-commonmark/unnamed-chunk-20-1.png)

## Principal Component Analysis (PCA)

PCA is a dimensionality reduction method that is popular for revealing
patterns in complex datasets.

### Analysis of UK food data

Let’s look at some data on eating habits of folks from the UK to see if
there are patterns and trends that have some regions being distinct from
others.

### Data import

The data is made available in CSV format so we can use `read.csv()`:

``` r
x <- read.csv("https://tinyurl.com/UK-foods", row.names = 1)
x
```

                        England Wales Scotland N.Ireland
    Cheese                  105   103      103        66
    Carcass_meat            245   227      242       267
    Other_meat              685   803      750       586
    Fish                    147   160      122        93
    Fats_and_oils           193   235      184       209
    Sugars                  156   175      147       139
    Fresh_potatoes          720   874      566      1033
    Fresh_Veg               253   265      171       143
    Other_Veg               488   570      418       355
    Processed_potatoes      198   203      220       187
    Processed_Veg           360   365      337       334
    Fresh_fruit            1102  1137      957       674
    Cereals                1472  1582     1462      1494
    Beverages                57    73       53        47
    Soft_drinks            1374  1256     1572      1506
    Alcoholic_drinks        375   475      458       135
    Confectionery            54    64       62        41

> Q1. How many rows and columns are in your new data frame named x? What
> R functions could you use to answer these questions?

You can use the R functions nrow() to return the row number, ncol() to
return the column number, and then dim() returns both. There are 17 rows
and 4 columns in the data frame.

``` r
nrow(x)
```

    [1] 17

``` r
ncol(x)
```

    [1] 4

``` r
dim(x)
```

    [1] 17  4

> Q2. Which approach to solving the `row-names problem` mentioned above
> do you prefer and why? Is one approach more robust than another under
> certain circumstances?

This method doesn’t work because it deletes the first column every time
you rerun the code

``` r
rownames(x) <- x[,1]
x <- x[,-1]
head(x)
```

        Wales Scotland N.Ireland
    105   103      103        66
    245   227      242       267
    685   803      750       586
    147   160      122        93
    193   235      184       209
    156   175      147       139

``` r
dim(x)
```

    [1] 17  3

This approach below is something that is preferred because it ensures
that when you rerun the code it does not delete the column. This is more
robust and safer when working in situations where you need to rerun the
code multiple times.

``` r
x <- read.csv("https://tinyurl.com/UK-foods", row.names = 1)
head(x)
```

                   England Wales Scotland N.Ireland
    Cheese             105   103      103        66
    Carcass_meat       245   227      242       267
    Other_meat         685   803      750       586
    Fish               147   160      122        93
    Fats_and_oils      193   235      184       209
    Sugars             156   175      147       139

Some plots:

``` r
barplot(as.matrix(x), beside=T, col=rainbow(nrow(x)))
```

![](Class07_Machine_Learning_files/figure-commonmark/unnamed-chunk-25-1.png)

> Q3. Changing what optional argument in the above barplot() function
> results in the following plot?

Changing beside to False instead of True makes a stacked bar plot.

``` r
barplot(as.matrix(x), beside=F, col=rainbow(nrow(x)))
```

![](Class07_Machine_Learning_files/figure-commonmark/unnamed-chunk-26-1.png)

``` r
library(tidyr)
```

    Warning: package 'tidyr' was built under R version 4.6.1

``` r
x_long <- x |>
  tibble::rownames_to_column("Food") |>
  pivot_longer(cols = -Food,
               names_to = "Country",
               values_to = "Consumption")
head(x_long)
```

    # A tibble: 6 × 3
      Food            Country   Consumption
      <chr>           <chr>           <int>
    1 "Cheese"        England           105
    2 "Cheese"        Wales             103
    3 "Cheese"        Scotland          103
    4 "Cheese"        N.Ireland          66
    5 "Carcass_meat " England           245
    6 "Carcass_meat " Wales             227

Initial plot:

``` r
library(ggplot2)
```

    Warning: package 'ggplot2' was built under R version 4.6.1

``` r
ggplot(x_long) +
  aes(x = Country, y = Consumption, fill = Food) +
  geom_col(position = "dodge") +
  theme_bw()
```

![](Class07_Machine_Learning_files/figure-commonmark/unnamed-chunk-28-1.png)

> Q4. Changing what optional argument in the above ggplot() code results
> in a stacked barplot figure?

You can change “dodge” to “stack” in position to create a stacked
barplot figure.

``` r
library(ggplot2)
ggplot(x_long) +
  aes(x = Country, y = Consumption, fill = Food) +
  geom_col(position = "stack") +
  theme_bw()
```

![](Class07_Machine_Learning_files/figure-commonmark/unnamed-chunk-29-1.png)

### Pairs plots and heatmaps

One plot that can be useful for relatively small datasets is a `pairs()`
plot:Changing what optional argument in the above ggplot() code results
in a stacked barplot figure?

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](Class07_Machine_Learning_files/figure-commonmark/unnamed-chunk-30-1.png)

> Q5. We can use the pairs() function to generate all pairwise plots for
> our countries. Can you make sense of the following code and resulting
> figure? What does it mean if a given point lies on the diagonal for a
> given plot?

The pairs() function in the code above creates grids of scatterplots to
compare the countries vs countries. It allows us to see whether the 2
have similar food consumptions through patterns. If the point lies on
the diagonal, this means both countries consume the same amount of food
for that specific food item.

``` r
library(pheatmap)
```

    Warning: package 'pheatmap' was built under R version 4.6.1

``` r
pheatmap( as.matrix(x) )
```

![](Class07_Machine_Learning_files/figure-commonmark/unnamed-chunk-31-1.png)

> Q6. Based on the pairs and heatmap figures, which countries cluster
> together and what does this suggest about their food consumption
> patterns? Can you easily tell what the main differences between N.
> Ireland and the other countries of the UK in terms of this data-set?

England, Wales, and Scotland cluster together and N. Ireland is grouped
further away. This suggests N. Ireland food consumption patterns differ
from the rest. The main differences are from the data points being
further away from the diagonal lines on the pairs() plot. I cannot tell
fairly easily but the data set broadly reveals that N. Ireland consumes
more Fresh Potatoes and Soft Drinks but less Fresh Fruit and Alcoholic
Drinks compared to the other 3.

> **Key-point**: Even relatively small datasets can prove challenging to
> interpret

Given that it is quite difficult to make sense of even this relatively
small data set. Hopefully, we can clearly see that a powerful analytical
method is absolutely necessary if we wish to observe trends and patterns
in larger datasets.

## PCA to the rescue!

The main function in “base” R for PCA is called `prcomp()`:

This function will require the transpose of our dataset

``` r
pca <- prcomp (t(x))
```

We can see how well or PCA results are doing in terms of *variance
captured* from the original data in each PC.

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 3.176e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

I can see what is in my `pca` result object by:

``` r
attributes(pca)
```

    $names
    [1] "sdev"     "rotation" "center"   "scale"    "x"       

    $class
    [1] "prcomp"

Of these `pca$x` is our main result. We can use it to make a results
figure often called a PCA plot (or score-plot).

``` r
pca$x
```

                     PC1         PC2        PC3           PC4
    England   -144.99315   -2.532999 105.768945 -4.894696e-14
    Wales     -240.52915 -224.646925 -56.475555  5.700024e-13
    Scotland   -91.86934  286.081786 -44.415495 -7.460785e-13
    N.Ireland  477.39164  -58.901862  -4.877895  2.321303e-13

> Q7. Complete the code below to generate a plot of PC1 and PC2. The
> second line adds text labels over the data points.

Completed code with blanks filled:

``` r
df <- as.data.frame(pca$x)
df$Country <- rownames(df)

ggplot(pca$x) +
  aes(x = PC1, y = PC2, label = rownames(pca$x)) +
  geom_point(size = 3) +
  geom_text(vjust = -0.5) +
  xlim(-270, 500) +
  xlab("PC1") +
  ylab("PC2") +
  theme_bw()
```

![](Class07_Machine_Learning_files/figure-commonmark/unnamed-chunk-36-1.png)

> Q8. Customize your plot so that the colors of the country names match
> the colors in our UK and Ireland map and table at start of this
> document.

``` r
library(ggplot2)
ggplot(pca$x, aes(PC1, PC2)) + 
  geom_point(col = c("orange", "red", "blue", "darkgreen"))
```

![](Class07_Machine_Learning_files/figure-commonmark/unnamed-chunk-37-1.png)

Remade the graph:

``` r
df <- as.data.frame(pca$x)
df$Country <- rownames(df)
colors <- c("England" = "orange", "Scotland" = "blue", "Wales" = "red", "N.Ireland" = "darkgreen")

ggplot(pca$x) +
  aes(x = PC1, y = PC2, label = rownames(pca$x), color =  rownames(pca$x)) +
  geom_point(size = 3) +
  geom_text(vjust = -0.5) +
  scale_color_manual(values = colors) +
  xlim(-270, 500) +
  xlab("PC1") +
  ylab("PC2") +
  theme_bw()
```

![](Class07_Machine_Learning_files/figure-commonmark/unnamed-chunk-38-1.png)

A “loadings plot” can show us how the original dimensions/variables
contribute to our new PC axis. This is detailed in the `pca$rotation`
component of our result object:

``` r
ggplot(pca$rotation) +
  aes(PC1, rownames(pca$rotation)) +
  geom_col()
```

![](Class07_Machine_Learning_files/figure-commonmark/unnamed-chunk-39-1.png)

## Digging deeper (variable loadings)

``` r
ggplot(pca$rotation) +
  aes(x = PC1, 
      y = reorder(rownames(pca$rotation), PC1)) +
  geom_col(fill = "steelblue") +
  xlab("PC1 Loading Score") +
  ylab("") +
  theme_bw() +
  theme(axis.text.y = element_text(size = 9))
```

![](Class07_Machine_Learning_files/figure-commonmark/unnamed-chunk-40-1.png)

> Q9. Generate a similar `loadings plot` for PC2. What two food groups
> feature prominantely and what does PC2 mainly tell us about?

In the PC1 plot, the fresh potatoes and soft drinks are both at the top
but now in the PC2 plot, the soft drinks are at the top but the fresh
potatoes are at the bottom. The two groups feature prominently in PC2
are fresh potatoes and soft drinks. It mainly tells us the 2nd largest
source of variance in data, showing the second most defining difference
between the countries.

``` r
ggplot(pca$rotation) +
  aes(x = PC2, y = reorder(rownames(pca$rotation), PC2)) +
  geom_col(fill = "steelblue") +
  xlab("PC2 Loading Score") +
  ylab("") +
  theme_bw() +
  theme(axis.text.y = element_text(size = 9))
```

![](Class07_Machine_Learning_files/figure-commonmark/unnamed-chunk-41-1.png)
