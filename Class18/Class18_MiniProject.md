# Class 18: Pertussis and the CMI-PB project
Tyler Takeshima TSN: 200166223

- [Background](#background)
- [Case numbers over time](#case-numbers-over-time)
- [Exploring CMI-PB Data](#exploring-cmi-pb-data)
- [Examine IgG Ab titer levels](#examine-igg-ab-titer-levels)
- [Obtaining CMI-PB RNASeq data](#obtaining-cmi-pb-rnaseq-data)

## Background

Pertussis (more commonly known as whooping cough) is a highly contagious
respiratory disease caused by the bacterium Bordetella pertussis (Figure
1). People of all ages can be infected leading to violent coughing fits
followed by a characteristic high-pitched “whoop” like intake of breath.
Children have the highest risk for severe complications and death.
Recent estimates from the WHO indicate that ~16 million cases and
200,000 infant deaths are due to pertussis annually (Black et al. 2010).

## Case numbers over time

The CDC tracks Pertussis case numbers in the US since 1920s.

> Q1. Using either the archival file (pertussis.csv) or the most recent
> data on the NNDSS assign the CDC pertussis case number data to a data
> frame called cdc and use ggplot to make a plot of case numbers over
> time.

``` r
library(ggplot2)
```

    Warning: package 'ggplot2' was built under R version 4.6.1

``` r
library(readr)
```

    Warning: package 'readr' was built under R version 4.6.1

``` r
cdc <- read_csv("pertussis.csv")
```

    Rows: 104 Columns: 3
    ── Column specification ────────────────────────────────────────────────────────
    Delimiter: ","
    chr (1): Status
    dbl (1): Year
    num (1): Cases

    ℹ Use `spec()` to retrieve the full column specification for this data.
    ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
head(cdc)
```

    # A tibble: 6 × 3
       Year  Cases Status   
      <dbl>  <dbl> <chr>    
    1  1922 107473 Finalized
    2  1923 164191 Finalized
    3  1924 165418 Finalized
    4  1925 152003 Finalized
    5  1926 202210 Finalized
    6  1927 181411 Finalized

``` r
ggplot(cdc) +
    aes(x = Year, y = Cases) +
    geom_point() +
    geom_line() + 
    labs(title = "Pertussis Cases by Year (1922-2025)",
        y = "Number of Cases")
```

![](Class18_MiniProject_files/figure-commonmark/unnamed-chunk-3-1.png)

> Q2. Using the ggplot geom_vline() function add lines to your previous
> plot for the 1948 introduction of the wP vaccine (DTP) and the 1992
> switch to aP vaccine (DTaP), along with the roll-out of “booster
> shots” in 2005 (Tdap). See example in the hint below. What do you
> notice?

``` r
ggplot(cdc) +
    aes(x = Year, y = Cases) +
    geom_point() +
    geom_line() + 
    labs(title = "Pertussis Cases by Year (1922-2025)",
        y = "Number of Cases") +
    geom_vline(xintercept = 1948, col = "blue", linetype = "dashed") +
    geom_vline(xintercept = 1992, col = "red", linetype = "dashed") +
    geom_vline(xintercept = 2005, col = "darkgreen", linetype = "dashed") 
```

![](Class18_MiniProject_files/figure-commonmark/unnamed-chunk-4-1.png)

> Q3. Describe what happened after the introduction of the aP vaccine?
> Do you have a possible explanation for the observed trend?

The CDC data shows that the pertussis cases are increasing as the cases
dip down significantly from 1950 and then start to have a peak and rise
at 2005 soon after the aP introduction in 1992. Possible explanations is
bacteria gaining vaccine immunity or people possibly also not getting
the vaccine.

## Exploring CMI-PB Data

``` r
library(jsonlite)
```

``` r
subject <- read_json("https://www.cmi-pb.org/api/subject", simplifyVector = TRUE)
```

``` r
head(subject, 3)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          2          wP         Female Not Hispanic or Latino White
    3          3          wP         Female                Unknown White
      year_of_birth date_of_boost      dataset
    1    1986-01-01    2016-09-12 2020_dataset
    2    1968-01-01    2019-01-28 2020_dataset
    3    1983-01-01    2016-10-10 2020_dataset

> Q4. How many aP and wP infancy vaccinated subjects are in the dataset?

There are 87 aP subjects and 85 wP vaccinated subjects.

``` r
table(subject$infancy_vac)
```

    aP wP 
    87 85 

> Q5. How many Male and Female subjects/patients are in the dataset?

There are 112 Females and 60 Females in this dataset.

``` r
table(subject$biological_sex)
```

    Female   Male 
       112     60 

> Q6. What is the breakdown of race and biological sex (e.g. number of
> Asian females, White males etc…)?

Females: 0 American Indian/Alaska Native, 32 Asian, 2 Black or African
American, 15 more than one race, 1 Native Hawaiian or Other Pacific
Islander, 14 Unknown/Not Reported, 48 White

Males: 1 American Indian/Alaska Native, 12 Asian, 3 Black or African
American, 4 more than one race, 1 Native Hawaiian or Other Pacific
Islander, 7 Unknown/Not Reported, 32 White

``` r
table(subject$race, subject$biological_sex)
```

                                               
                                                Female Male
      American Indian/Alaska Native                  0    1
      Asian                                         32   12
      Black or African American                      2    3
      More Than One Race                            15    4
      Native Hawaiian or Other Pacific Islander      1    1
      Unknown or Not Reported                       14    7
      White                                         48   32

``` r
library(lubridate)
```

    Warning: package 'lubridate' was built under R version 4.6.1

    Attaching package: 'lubridate'

    The following objects are masked from 'package:base':

        date, intersect, setdiff, union

``` r
today()
```

    [1] "2026-12-03"

``` r
today() - ymd("2000-01-01")
```

    Time difference of 9833 days

``` r
time_length(today() - ymd("2000-01-01"), "years")
```

    [1] 26.92129

``` r
subject$age <- today() - ymd(subject$year_of_birth)
```

> Q7. Using this approach determine (i) the average age of wP
> individuals, (ii) the average age of aP individuals; and (iii) are
> they significantly different?

1)  The average age of wP individuals is 38
2)  The average age of aP individuals is 29
3)  Yes they are significantly different as their p value is 2.2e-16

``` r
library(dplyr)
```

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r
ap <- subject |> filter(infancy_vac == "aP")

round(summary(time_length(ap$age, "years")))
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
         24      28      29      29      30      36 

``` r
wp <- subject |> filter(infancy_vac == "wP")
round(summary(time_length(wp$age, "years")))
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
         24      34      36      38      41      59 

``` r
t.test(time_length(wp$age, "years"), time_length(ap$age, "years"))
```

        Welch Two Sample t-test

    data:  time_length(wp$age, "years") and time_length(ap$age, "years")
    t = 12.918, df = 104.03, p-value < 2.2e-16
    alternative hypothesis: true difference in means is not equal to 0
    95 percent confidence interval:
      7.407351 10.094058
    sample estimates:
    mean of x mean of y 
     37.56734  28.81663 

> Q8. Determine the age of all individuals at time of boost?

Each value provided below is subject age in years of approximate age of
their boost (ex: ~30.7 yrs old)

``` r
int <- ymd(subject$date_of_boost) - ymd(subject$year_of_birth)
age_at_boost <- time_length(int, "year")
head(age_at_boost)
```

    [1] 30.69678 51.07461 33.77413 28.65982 25.65914 28.77481

> Q9. With the help of a faceted boxplot or histogram (see below), do
> you think these two groups are significantly different?

With the help of the histogram below, the red aP graph shows a
clustering on the lower age left side but blue wP graph shows a heavy
skew throughout the right higher age values.

``` r
ggplot(subject) +
  aes(time_length(age, "year"),
      fill=as.factor(infancy_vac)) +
  geom_histogram(show.legend=FALSE) +
  facet_wrap(vars(infancy_vac), nrow=2) +
  xlab("Age in years")
```

    `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

![](Class18_MiniProject_files/figure-commonmark/unnamed-chunk-16-1.png)

``` r
specimen <- read_json("https://cmi-pb.org/api/v5_1/specimen", simplifyVector = TRUE) 
titer <- read_json("https://cmi-pb.org/api/v5_1/plasma_ab_titer", simplifyVector = TRUE)
```

> Q10. Complete the code to join specimen and subject tables to make a
> new merged data frame containing all specimen records aong with their
> associated subject details:

``` r
meta <- inner_join(specimen, subject)
```

    Joining with `by = join_by(subject_id)`

``` r
dim(meta)
```

    [1] 1503   14

``` r
head(meta)
```

      specimen_id subject_id actual_day_relative_to_boost
    1           1          1                           -3
    2           2          1                            1
    3           3          1                            3
    4           4          1                            7
    5           5          1                           11
    6           6          1                           32
      planned_day_relative_to_boost specimen_type visit infancy_vac biological_sex
    1                             0         Blood     1          wP         Female
    2                             1         Blood     2          wP         Female
    3                             3         Blood     3          wP         Female
    4                             7         Blood     4          wP         Female
    5                            14         Blood     5          wP         Female
    6                            30         Blood     6          wP         Female
                   ethnicity  race year_of_birth date_of_boost      dataset
    1 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    2 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    3 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    4 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    5 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    6 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
             age
    1 14946 days
    2 14946 days
    3 14946 days
    4 14946 days
    5 14946 days
    6 14946 days

> Q11. Now using the same procedure join meta with titer data so we can
> further analyze this data in terms of time of visit aP/wP, male/female
> etc.

``` r
abdata <- inner_join(titer, meta)
```

    Joining with `by = join_by(specimen_id)`

``` r
dim(abdata)
```

    [1] 61956    21

> Q12. How many specimens (i.e. entries in abdata) do we have for each
> isotype?

IgE has 6698, IgG has 7265, IgG1 has 11993, IgG2 has 12000, IgG3 has
12000, IgG4 has 12000

``` r
table(abdata$isotype)
```

      IgE   IgG  IgG1  IgG2  IgG3  IgG4 
     6698  7265 11993 12000 12000 12000 

> Q What are the different \$dataset values in abdata and what do you
> notice about the number of rows for the most “recent” dataset?

Below are the different values, I notice there are fewer rows than
earlier datasets. This is because of the followups and updated data
collected.

``` r
table(abdata$dataset)
```

    2020_dataset 2021_dataset 2022_dataset 2023_dataset 
           31520         8085         7301        15050 

## Examine IgG Ab titer levels

> Q13. Complete the following code to make a summary boxplot of Ab titer
> levels (MFI) for all antigens:

``` r
igg <- abdata |> filter(isotype == "IgG")
head(igg)
```

      specimen_id isotype is_antigen_specific antigen        MFI MFI_normalised
    1           1     IgG                TRUE      PT   68.56614       3.736992
    2           1     IgG                TRUE     PRN  332.12718       2.602350
    3           1     IgG                TRUE     FHA 1887.12263      34.050956
    4          19     IgG                TRUE      PT   20.11607       1.096366
    5          19     IgG                TRUE     PRN  976.67419       7.652635
    6          19     IgG                TRUE     FHA   60.76626       1.096457
       unit lower_limit_of_detection subject_id actual_day_relative_to_boost
    1 IU/ML                 0.530000          1                           -3
    2 IU/ML                 6.205949          1                           -3
    3 IU/ML                 4.679535          1                           -3
    4 IU/ML                 0.530000          3                           -3
    5 IU/ML                 6.205949          3                           -3
    6 IU/ML                 4.679535          3                           -3
      planned_day_relative_to_boost specimen_type visit infancy_vac biological_sex
    1                             0         Blood     1          wP         Female
    2                             0         Blood     1          wP         Female
    3                             0         Blood     1          wP         Female
    4                             0         Blood     1          wP         Female
    5                             0         Blood     1          wP         Female
    6                             0         Blood     1          wP         Female
                   ethnicity  race year_of_birth date_of_boost      dataset
    1 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    2 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    3 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    4                Unknown White    1983-01-01    2016-10-10 2020_dataset
    5                Unknown White    1983-01-01    2016-10-10 2020_dataset
    6                Unknown White    1983-01-01    2016-10-10 2020_dataset
             age
    1 14946 days
    2 14946 days
    3 14946 days
    4 16042 days
    5 16042 days
    6 16042 days

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen) +
  geom_boxplot() + 
  xlim(0, 75) +
  facet_wrap(vars(visit), nrow = 2)
```

    Warning: Removed 5 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](Class18_MiniProject_files/figure-commonmark/unnamed-chunk-23-1.png)

> Q14. What antigens show differences in the level of IgG antibody
> titers recognizing them over time? Why these and not others?

PT, PRN, FIM2/3, and FHA according to the graphs above show increases
and then declines in IgG antibody after the booster shot, non-pertussis
controls are stable.

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen, col=infancy_vac ) +
  geom_boxplot(show.legend = FALSE) + 
  facet_wrap(vars(visit), nrow=2) +
  xlim(0,75) +
  theme_bw()
```

    Warning: Removed 5 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](Class18_MiniProject_files/figure-commonmark/unnamed-chunk-24-1.png)

``` r
igg |>
ggplot() +
  aes(MFI_normalised, antigen, col=infancy_vac ) +
  geom_boxplot(show.legend = FALSE) + 
  xlim(0,75) +
  facet_wrap(vars(infancy_vac, visit), nrow=2) +
  theme(axis.text.x = element_text(angle = 45, hjust = 1))
```

    Warning: Removed 5 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](Class18_MiniProject_files/figure-commonmark/unnamed-chunk-25-1.png)

> Q15. Filter to pull out only two specific antigens for analysis and
> create a boxplot for each. You can chose any you like. Below I picked
> a “control” antigen (“OVA”, that is not in our vaccines) and a clear
> antigen of interest (“FIM2/3”, one of the key virulence factors
> produced by the bacterium B. pertussis).

``` r
igg |>
  filter(antigen %in% c("FIM2/3", "OVA")) |>
  filter(visit %in% c(1:8)) |>
  ggplot() +
  aes(x = MFI_normalised,
      y = antigen,
      col = infancy_vac) +
  geom_boxplot(show.legend = FALSE) +
  facet_wrap(vars(visit), nrow = 2) +
  theme_bw()
```

![](Class18_MiniProject_files/figure-commonmark/unnamed-chunk-26-1.png)

``` r
igg |>
  filter(antigen %in% c("FIM2/3", "PT")) |>
  filter(visit %in% c(1:8)) |>
  ggplot() +
  aes(x = MFI_normalised,
      y = antigen,
      col = infancy_vac) +
  geom_boxplot(show.legend = FALSE) +
  facet_wrap(vars(visit), nrow = 2) +
  theme_bw()
```

![](Class18_MiniProject_files/figure-commonmark/unnamed-chunk-27-1.png)

> Q16. What do you notice about these two antigens time courses? What
> other antigens follow this trend of FIM2/3 and why?

Looking at the two antigens above, the OVA shows not much change and
remains flat across the visits. THe FIM2/3 on the other hand, IgG
antibodies rise after vaccine and peak on visit 5, they then decline
from visit 5 till 8. Other antigens that follow this trend are PT as
shown above, PT also follows an increase and change in values. It is
likely due to the fact that these proteins are all from the same
pertussis antigens in the aP booster vaccine.

> Q17. Do you see any clear difference in aP vs. wP responses?

No, there is not a clear difference in aP vs. wP IgG antibody responses
in the plots. Both show a large overlap of its trends which rise after
booster, peak, and then decline till the last visit.

``` r
abdata |> 
  filter(dataset == "2021_dataset") |> 
  filter(isotype == "IgG") |>
  filter(antigen == "PT") |>
  ggplot() +
    aes(x=planned_day_relative_to_boost,
        y=MFI_normalised,
        col=infancy_vac,
        group=subject_id) +
    geom_point() +
    geom_line() +
    geom_vline(xintercept=0, linetype="dashed") +
    geom_vline(xintercept=14, linetype="dashed") +
  labs(title="2021 dataset IgG PT",
       subtitle = "Dashed lines indicate day 0 (pre-boost) and 14 (apparent peak levels)")
```

![](Class18_MiniProject_files/figure-commonmark/unnamed-chunk-28-1.png)

> Bonus Can you make a plot with a smooth trend line for wP and aP.

``` r
abdata |> 
  filter(dataset == "2021_dataset") |> 
  filter(isotype == "IgG") |>
  filter(antigen == "PT") |>
  ggplot() +
    aes(x=planned_day_relative_to_boost,
        y=MFI_normalised,
        col=infancy_vac,
        group=subject_id) +
    geom_point() +
    geom_line() +
    geom_smooth(aes(group = infancy_vac), se = FALSE) +
    geom_vline(xintercept=0, linetype="dashed") +
    geom_vline(xintercept=14, linetype="dashed") +
  labs(title="2021 dataset IgG PT",
       subtitle = "Dashed lines indicate day 0 (pre-boost) and 14 (apparent peak levels)")
```

    `geom_smooth()` using method = 'loess' and formula = 'y ~ x'

![](Class18_MiniProject_files/figure-commonmark/unnamed-chunk-29-1.png)

## Obtaining CMI-PB RNASeq data

``` r
url <- "https://www.cmi-pb.org/api/v2/rnaseq?versioned_ensembl_gene_id=eq.ENSG00000211896.7"

rna <- read_json(url, simplifyVector = TRUE) 
```

``` r
meta <- inner_join(specimen, subject)
```

    Joining with `by = join_by(subject_id)`

``` r
ssrna <- inner_join(rna, meta)
```

    Joining with `by = join_by(specimen_id)`

> Q18. Make a plot of the time course of gene expression for IGHG1 gene
> (i.e. a plot of visit vs. tpm).

``` r
ggplot(ssrna) +
  aes(visit, tpm, group=subject_id) +
  geom_point() +
  geom_line(alpha=0.2)
```

![](Class18_MiniProject_files/figure-commonmark/unnamed-chunk-32-1.png)

> Q19.: Change your last plot to use x axis of
> planned_day_relative_to_boost and filter to include only days less
> than 100. What do you notice about the expression of this gene
> (i.e. when is it at it’s maximum level)?

For the expression of this gene, I notice that it increases rapidly
after booster and reaches the max around day 7.

``` r
ssrna |>
  filter(planned_day_relative_to_boost < 100) |>
ggplot() +
  aes(planned_day_relative_to_boost, tpm, group=subject_id, col = infancy_vac) +
  geom_point() +
  geom_line(alpha=0.2)
```

![](Class18_MiniProject_files/figure-commonmark/unnamed-chunk-33-1.png)

> Q20. Does this pattern in time match the trend of antibody titer data?
> If not, why not? What peaks first gene expression or antibody levels?

No, the pattern does not match the antibody tier data. The gene
expression peaks first around day 7 but the serum antibody peaks around
day 14 and stays elevated longer. This is because gene expression (DNA)
must be transcribed to mRNA before they can create the IgG antibody
proteins so it makes sense why gene expression peaks first.

> Bonus: Can you make the same plot for the CCL3 gene? Any difference
> between aP and wP?

Majority of the values still have the same trends and overlap between aP
and wP.

``` r
ccl3 <- read_json("https://www.cmi-pb.org/api/v2/rnaseq?versioned_ensembl_gene_id=eq.ENSG00000277632.1", simplifyVector = TRUE)
```

``` r
ccl3 |>
  filter(versioned_ensembl_gene_id == "ENSG00000277632.1") |>
  inner_join(meta) |>
  filter(planned_day_relative_to_boost < 100) |>
  ggplot() +
  aes(planned_day_relative_to_boost, tpm,
      group = subject_id, col = infancy_vac) +
  geom_point() +
  geom_line(alpha = 0.2) +
  labs(title = "CCL3 Gene Expression Over Time")
```

    Joining with `by = join_by(specimen_id)`

![](Class18_MiniProject_files/figure-commonmark/unnamed-chunk-35-1.png)
