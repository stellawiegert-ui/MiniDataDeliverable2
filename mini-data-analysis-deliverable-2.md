# Mini Data-Analysis: Deliverable 2


Total points available: 61

# Task 0: Setup

Begin by loading your data and the tidyverse package below:

**0.1: Load Packages**

Typically, R Packages are loaded in at the very beginning of the
analysis. If you later want to use other packages, please come back and
add them here:

``` r
library(tidyverse)
library(diversedata)
library(moderndive)
library(here)

#--- Add any other packages below this line ---#
glimpse(genderassessment)
```

    Rows: 2,000
    Columns: 29
    $ company                           <chr> "3M", "Asos", "A.P. Moller - Maersk"…
    $ country                           <chr> "United States", "United Kingdom", "…
    $ region                            <chr> "North America", "Europe & Central A…
    $ industry                          <chr> "Chemicals", "Apparel & Footwear", "…
    $ ownership                         <chr> "Public", "Public", "Public", "Publi…
    $ year                              <dbl> 2023, 2023, 2024, 2023, 2023, 2023, …
    $ score                             <dbl> 11.3, 16.9, 10.9, 12.8, 15.4, 10.0, …
    $ percent_score                     <dbl> 22, 32, 21, 25, 30, 19, 24, 25, 0, 1…
    $ strategic_action                  <dbl> 1, 1, 1, 1, 1, 0, 1, 1, 0, 1, 1, 0, …
    $ gender_targets                    <dbl> 0, 0, 1, 1, 0, 1, 1, 0, 0, 1, 0, 0, …
    $ gender_due_diligence              <dbl> 0, 0, 0, 1, 0, 0, 1, 0, 0, 0, 1, 0, …
    $ grievance_mechanisms              <dbl> 0.0, 2.0, 2.0, 2.0, 2.0, 2.0, 2.0, 2…
    $ stakeholder_engagement            <dbl> 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, …
    $ corrective_action                 <dbl> 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, …
    $ gender_leadership                 <dbl> 0, 3, 0, 0, 2, 1, 1, 2, 0, 0, 0, 1, …
    $ development_recruitment           <dbl> 0, 1, 1, 1, 1, 0, 0, 1, 0, 1, 2, 0, …
    $ employee_data_by_sex              <dbl> 0, 0, 0, 0, 0, 0, 0, 2, 0, 0, 1, 3, …
    $ supply_chain_gender_leadership    <dbl> 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, …
    $ enabling_environment_union_rights <dbl> 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, …
    $ gender_procurement                <dbl> 1, 0, 0, 0, 1, 0, 0, 2, 0, 0, 0, 0, …
    $ gender_pay_gap                    <dbl> 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 2, 0, …
    $ carer_leave_paid                  <dbl> 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 2, 0, …
    $ childcare_support                 <dbl> 0, 1, 0, 0, 2, 0, 0, 1, 0, 1, 2, 2, …
    $ flex_work                         <dbl> 2, 1, 0, 0, 1, 1, 2, 2, 0, 0, 0, 1, …
    $ living_wage_supply_chain          <dbl> 0, 2, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, …
    $ health_safety                     <dbl> 1.0, 0.5, 1.0, 1.0, 1.0, 1.0, 0.5, 0…
    $ health_safety_supply_chain        <dbl> 2, 2, 2, 2, 2, 2, 1, 0, 0, 1, 2, 2, …
    $ violence_prevention               <dbl> 1.0, 0.5, 1.0, 1.0, 1.0, 1.0, 1.0, 1…
    $ violence_remediation              <dbl> 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, …

# Task 1: Your Research Questions

### 1.1: Write Research Questions (1 point)

First, write out the two research questions you defined in Milestone 1.
If you’d like to refine them, you can do so here and just write the new
question. This will guide your work through Milestone 2:

<!-------------------------- Start your work below ---------------------------->

Q1 (Primary): Is there a relationship between scores in
leadership-measuring categories and pay-related categories?

Q2 (Secondary): Does this differ by type of company and across regions?

<!----------------------------------------------------------------------------->

# Task 2: Summarizing Your Data

### 2.1: Summarize Over Levels of a Categorical Variable **(8 points)**

Use your `tidyverse` knowledge to create one table that calculates mean
of one numeric variable for each of the levels of another categorical
variable (for example, the mean age of each class in the titanic data).

Show the outputted table.

<!-------------------------- Start your work below ---------------------------->

``` r
genderassessment |>
  group_by(region) |>
  summarize(mean(score))
```

    # A tibble: 7 × 2
      region                     `mean(score)`
      <chr>                              <dbl>
    1 East Asia & Pacific                 6.19
    2 Europe & Central Asia               9.98
    3 Latin America & Caribbean           7.34
    4 Middle East & North Africa          4.06
    5 North America                       9.44
    6 South Asia                          6.58
    7 Sub-Saharan Africa                  5.77

``` r
genderassessment |>
  group_by(country) |>
  summarize(mean(score))
```

    # A tibble: 87 × 2
       country    `mean(score)`
       <chr>              <dbl>
     1 Algeria             1.1 
     2 Angola              0.58
     3 Argentina           5.61
     4 Australia          12.4 
     5 Austria            10.1 
     6 Azerbaijan          0   
     7 Bangladesh          0   
     8 Belgium             9.24
     9 Bermuda             6.4 
    10 Brazil              8.35
    # ℹ 77 more rows

<!----------------------------------------------------------------------------->

### 2.2: Plot Distributions (8 points)

- **2.2.1** Use `ggplot` to plot the distribution of one of the numeric
  variables in your tidied data set.

- **2.2.2** Use `ggplot` to create a visualization showing the relative
  proportions of each category/level for one of categorical variable in
  your tidied data set.

Clearly label the variable that is being plotted in each plot. Make sure
the output is as clear as possible, provide an English title along with
readable x and y column names

<!-------------------------- Start your work below ---------------------------->

``` r
genderassessment |>
  ggplot(aes(x=score)) +
  geom_histogram(bins = 50) +
  labs(x = "Overall Gender Score", 
       y = "Count", 
       title = "Distribution of Scores across all companies and regions")
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-3-1.png)

``` r
genderassessment |>
  ggplot(aes(x=region)) +
  geom_bar() +
  coord_flip() +
  labs(x = "Count of Companies", 
       y = "Regions", 
       title = "Measure of how many companies were sampled per region")
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-3-2.png)

<!----------------------------------------------------------------------------->

# Task 3: Exploring Relationships

### 3.1: Visualize Relationships **(12 points)**

Now, for *each* of your research questions, choose one Graphing Task.
Discuss the results (does this help answer your research question, or
point toward more things to further explore?).

Ensure that the output of each operation is printed!

Also make sure that you’re using `dplyr` and `ggplot2` rather than base
R. Outside of this project, you may find that you prefer using base R
functions for certain tasks, and that’s just fine! But part of this
project is for you to practice the tools we learned in class, which is
dplyr and ggplot2.

**Graphing Tasks:**

- G1. Create a graph of your choosing, make one of the axes logarithmic,
  and format the axes labels so that they are easier to read but still
  say what is being measured (log-scaled).

- G2. Make a graph where it makes sense to customize the alpha
  transparency.

- G3. Create a graph that has at least two geom\_\* layers.

- G4. Create 3 histograms, with each histogram having different sized
  bins. Pick the “best” one and explain why it is the best.

- G5: Create a graph where you map the colour of a line/point/plot to
  the level of categorical variable, using a colourblind-friendly
  palette

- G6: Create a plot that involves facets (sub-panels)

All of your plots should follow the guidelines presented in class with
clear axis labels, titles, etc.

<!------------------------- Start your work below ----------------------------->

**Primary Question:** Is there a relationship between scores in
leadership-measuring categories and pay-related categories?

Task:

``` r
# Plot 1
genderassessment |>
  rowwise() |>
  mutate(leadership_score = sum(gender_leadership, supply_chain_gender_leadership),
         pay_score = sum(gender_pay_gap, carer_leave_paid, living_wage_supply_chain)) |>
  ungroup() -> gender_new_scores

gender_new_scores |>
  ggplot(aes(x=leadership_score, y=pay_score, color=ownership)) +
  geom_point(alpha = 0.5) +
  geom_jitter() +
  labs(x = "Summed Leadership Score", 
       y = "Summed Pay Score", 
       title = "Relationship Between leadership and pay scores")
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-4-1.png)

Discussion: There appears to be a negative correlation between
leadership scores and pay scores. As a companies leadership score
increases, their pay score decreases. However, the majority of the
companies assessed cluster at both poor leadership and pay scores, with
almost all of the private and government companies clustering there.
Public companies have the most instances of moderate to good pay and
leadership scores.

**Secondary Question:** Does this differ by type of company and across
regions?

Task:

``` r
gender_new_scores |>
  ggplot(aes(x=leadership_score, y=pay_score, color=ownership)) +
  geom_point(alpha = 0.5) +
  geom_jitter() +
  facet_wrap("region") +
  labs(x = "Summed Leadership Score", 
       y = "Summed Pay Score", 
       title = "Relationship Between leadership and pay scores")
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-5-1.png)

``` r
# Plot 2
gender_new_scores |>
  ggplot(aes(x=leadership_score)) +
  geom_histogram(bins = 30) +
  facet_wrap("region") +
  labs(title = "Distribution of Scores across all regions")
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-6-1.png)

``` r
gender_new_scores |>
  ggplot(aes(x=leadership_score)) +
  geom_histogram(bins = 30) +
  facet_wrap("ownership") +
  labs(title = "Distribution of Scores across all company types")
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-6-2.png)

``` r
gender_new_scores |>
  ggplot(aes(x=pay_score)) +
  geom_histogram(bins = 30) +
  facet_wrap("region") +
  labs(title = "Distribution of Scores across all regions")
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-6-3.png)

``` r
gender_new_scores |>
  ggplot(aes(x=pay_score)) +
  geom_histogram(bins = 30) +
  facet_wrap("ownership") +
  labs(title = "Distribution of Scores across all company types")
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-6-4.png)

Discussion: There appears to be small differences in the correlation
between leadership scores and pay scores across region and company
types. For region, Europe and Central Asian companies have a greater
share of their companies that score higher in both categories, as well
as East Asia and the Pacific. North America only scores high in the
leadership score category rather than just the pay category. But each
region does show a variable relationship between the two scoring
categories. Additionally, although there is a significantly larger
amount of Public companies that were sampled, they do tend to have
higher pay scores and leadership scores than both government and private
companies.

<!----------------------------------------------------------------------------->

### 3.2: Fit a Model **(3 points)**

Fit a linear model or run a hypothesis test that provides insight on
this variable with respect to the research question. Store the model
object as a variable, and print its output to screen.

<!-------------------------- Start your work below ---------------------------->

``` r
single_slope <- lm(leadership_score ~ pay_score, data = gender_new_scores)
single_slope
```


    Call:
    lm(formula = leadership_score ~ pay_score, data = gender_new_scores)

    Coefficients:
    (Intercept)    pay_score  
         0.3825       0.1945  

<!----------------------------------------------------------------------------->

### 3.3: Investigate Your Model (3 points)

Produce something relevant from your fitted model: either predictions on
Y, or a single value like a regression coefficient or a p-value.

- Be sure to indicate in writing what you chose to produce.
- Your code should either output a tibble (in which case you should
  indicate the column that contains the thing you’re looking for), or
  the thing you’re looking for itself. -\> looking at the p-value for
  the first table and p-value and F-statistic for the second table.
- Obtain your results using the `moderndive` package we have used in
  class.

<!-------------------------- Start your work below ---------------------------->

``` r
get_regression_table(single_slope)
```

    # A tibble: 2 × 7
      term      estimate std_error statistic p_value lower_ci upper_ci
      <chr>        <dbl>     <dbl>     <dbl>   <dbl>    <dbl>    <dbl>
    1 intercept    0.383     0.019     20.3        0    0.346    0.419
    2 pay_score    0.195     0.022      8.77       0    0.151    0.238

``` r
summary(single_slope)
```


    Call:
    lm(formula = leadership_score ~ pay_score, data = gender_new_scores)

    Residuals:
        Min      1Q  Median      3Q     Max 
    -1.5496 -0.3825 -0.3825  0.6175  4.6175 

    Coefficients:
                Estimate Std. Error t value Pr(>|t|)    
    (Intercept)  0.38252    0.01884  20.300   <2e-16 ***
    pay_score    0.19452    0.02219   8.766   <2e-16 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Residual standard error: 0.7714 on 1998 degrees of freedom
    Multiple R-squared:  0.03704,   Adjusted R-squared:  0.03655 
    F-statistic: 76.85 on 1 and 1998 DF,  p-value: < 2.2e-16

``` r
#diagnostic plots
#qqplot

gender_new_scores$residuals <- residuals(single_slope)
gender_new_scores$color <- as.factor(gender_new_scores$region)
gender_new_scores$color2 <- as.factor(gender_new_scores$ownership)

ggplot(gender_new_scores, aes(sample = residuals, color=color)) +
  stat_qq() +
  stat_qq_line(color = "red", linewidth = 1)
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-9-1.png)

``` r
ggplot(gender_new_scores, aes(sample = residuals, color=color2)) +
  stat_qq() +
  stat_qq_line(color = "red", linewidth = 1)
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-9-2.png)

``` r
#independence colored by region

#pay on logarithmic scale after doing a fitted versus residuals and then making it logarithmic as well


ggplot(single_slope, aes(x=.fitted, y=.resid))+
  geom_point() +
  geom_jitter() +
  geom_hline(yintercept = 0, linetype = "dashed", color = "red")
```

    Warning: `fortify(<lm>)` was deprecated in ggplot2 4.0.0.
    ℹ Please use `broom::augment(<lm>)` instead.
    ℹ The deprecated feature was likely used in the ggplot2 package.
      Please report the issue at <https://github.com/tidyverse/ggplot2/issues>.

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-9-3.png)

<!----------------------------------------------------------------------------->

# Task 4: Reading and writing data

Get set up for this exercise by making a folder called `output` in the
top level of your project folder / repository. You’ll be saving things
there.

### 4.1 Output Using `here()` (3 points)

Take a summary table that you made from Task 2.1, and write it as a csv
file in your `output` folder. Use the `here::here()` function.

- **Robustness criteria**: You should be able to move your Mini Project
  repository / project folder to some other location on your computer,
  or move this very `.qmd` file to another location within your project
  repository / folder, and your code should still work.
- **Reproducibility criteria**: You should be able to delete the csv
  file, and remake it simply by rendering this `.qmd` file.

<!-------------------------- Start your work below ---------------------------->

``` r
region_summary <- genderassessment |>
  group_by(region) |>
  summarize(mean(score))

write_csv(region_summary, here::here("/Users/stella/Downloads/MiniDataDeliverable2/output", "region_summary.csv"))
```

<!----------------------------------------------------------------------------->

### 4.2 Input Using `here()` (3 points)

Write your model object from Task 3.2 to an R binary file (an RDS), and
load it again. Be sure to save the binary file in your `output` folder.
Use the functions `saveRDS()` and `readRDS()`.

- The same robustness and reproducibility criteria as in 4.1 apply here.

<!-------------------------- Start your work below ---------------------------->

``` r
saveRDS(single_slope, here::here("/Users/stella/Downloads/MiniDataDeliverable2/output", "single_slope.rds"))

single_slope_loaded <- readRDS(here::here("/Users/stella/Downloads/MiniDataDeliverable2/output", "single_slope.rds"))

single_slope_loaded
```


    Call:
    lm(formula = leadership_score ~ pay_score, data = gender_new_scores)

    Coefficients:
    (Intercept)    pay_score  
         0.3825       0.1945  

<!----------------------------------------------------------------------------->

# Task 5: Tidy Your Submission Overall

Check over your document and GitHub repository for the following:

### 5.1: Coherence **(2 points)**

The document should read sensibly from top to bottom, with no major
continuity errors. An example of a major continuity error is having a
data set listed for Task 3 that is not part of one of the data sets
listed in Task 1.

### 5.2: Error-free code **(2 points)**

For full marks, all code in the document should run without error and be
completely reproducible.

### 5.3 README **(6 points)**

There should be a file named `README.md` at the top level of your
repository. Its contents should automatically appear when you visit the
repository on GitHub.

Minimum contents of the README file:

- In a sentence or two, explains what this repository is, so that
  future-you or someone else stumbling on your repository can be
  oriented to the repository.
- List the files/folders contained in the repository
- In a sentence or two, briefly explains how to engage with the
  repository. You can assume the person reading knows the material from
  CSI 2300. Basically, if a visitor to your repository wants to explore
  your project, what should they know? How can they reproduce your
  report?

### 5.4 Generative AI Disclosure **(3 points)**

In this course, Generative AI can be used in the following ways:

- to clarify concepts discussed in class

- as an “advanced search engine” (i.e., searching error codes)

- debugging code that students wrote and attempted to debug on their own

Generative AI **CANNOT** be used to generate text or code (including
comments) from scratch.

Any use of Generative AI must be disclosed.

**To disclose your use, please copy and paste the following template
into the README of your GitHub Repository and fill out the relevant
details** \[in square brackets\]. BE SPECIFIC. Saying you used it to
debug your code is not enough. Explicitly describe where you got stuck

Here is an example of a specific, explicit debug:

> “I had the error `attempt to apply non-function` after running my
> code. I used Claude to help me identify that this error was due to me
> attempting to multiply two numbers together without the use of a `*`,
> i.e. `(2)(3)` instead of `2*3`.”

``` markdown

## Generative AI Statement 

Generative AI (through [LIST MODELS USED, i.e. ChatGPT, CoPilot)] was used to 
help me complete  this assignment in the following ways. 

1. [Describe here]

2. [Describe here]

...

I affirm that Generative AI was not used to generate text, code, or comments for 
my assessments. 
```

If you did not use Generative AI, please include the following in your
README:

``` markdown

## Generative AI Statement 

Generative AI was not used in any way throughout this assignment.
```

Assessments suspected of having AI-generated text and/or code, or
assignments where the Generative AI use was not disclosed, will be
flagged and temporarily assigned a grade of zero. Students will be
required to meet with the instructor to receive a grade.

### 5.5 Output **(4 points)**

All output on GitHub is readable, recent and relevant:

- All `.qmd` files have been rendered to their output `.md` files.
- All rendered `.md` files are viewable without errors on Github.
  Examples of errors: Missing plots, “Sorry about that, but we can’t
  show files that are this big right now” messages, error messages from
  broken R code
- All of these output files are up-to-date – that is, they haven’t
  fallen behind after the source (`.qmd`) files have been updated.
- There should be no relic output files. For example, if you were
  rendering a `.qmd` to `.html`, but then changed the output to be only
  a markdown file, then the `.html` file is a relic and should be
  deleted.

# Step 4: Submission

### 4.1: Tag a Release **(1 point)**

To submit this milestone, tag a release on GitHub and submit the link to
Canvas.
