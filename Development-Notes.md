> **Core API update (2026-09-11):** The core redesign is implemented locally. See [API Specification](API-Specification) for the current calling conventions, denominators, interval formulas, and validation summary. The notes below preserve the design history; historical interval tables use the old subgroup critical value and are superseded by the executable package vignettes. Optional multi-outcome, contingency, epidemiologic, and presentation ideas remain separate work.

Random notes on updating/upgrading `freqtables`. Having worked with it for a couple of years now, there are some big changes that I think would make it more useful. 

## Issues to resolve

- I want to make `freq_table()` work well with `group_by()` for a least a couple of reasons.
  - That better fits the 'each function does one thing" paradigm of programming.
  - The `mean_tables()` function works with `group_by()`. I would like to have as much continuity as possible between `freqtables` and `meantables`.
  - Many users may assume that it works with `group_by()`.
  - It will make more sense if I decided to rename the results columns from `row_var` to `group_var`.
- The `freq_table()` function currently returns way more output than is typically needed.

## New function(s)

- `freq_tbl()`
  - This function will return a count and proportion only. The point is to calculate the n and proportion within levels of the grouping variables. That is all the `freq_tbl()` function is intended to do.

- `wald_ci()`
  - This function will return wald confidence intervals. Can be used in a pipeline after `freq_tbl()`. We also plan to use in inside of the `freq_table()` function.

- `logit_ci()`
  - This function will return logit-transformed confidence intervals. Can be used in a pipeline after `freq_tbl()`. We also plan to use in inside of the `freq_table()` function.

- `freq_tables()` **with an 's'**
  - I'm not 100% sure about this one yet.
  - This function would allow the user to pass more than one outcome variable. It would not return a larger table than one outcome variable. It would return multiple tables -- perhaps in the form of a list or nested data frame.
  - The intent is not to use this instead of the `tabler` package. Rather, it is just a convenience option for users. The `tabler` package will also be more general. 


## Examples of desired output for freq_tbl()

### One-way table

```
df |> 
  freq_tbl(diabetes)
```

will return:

| diabetes | n  | prop |
|----------|----|------|
| no       | 8  | 0.40 |
| yes      | 12 | 0.60 |

**Notice**:
- This is `freq_tbl()`, not `freq_table()`.
- The variable name in the column header. 
  - This behavior makes the output more compact and easy to read.
  - However, this behavior also makes programming tables of results more difficult because they don't naturally row bind together.
  - We can add a `col_headers = "col_names"` argument that users can adjust if they want generic column headers instead.
  - Additionally, we can advise users who want generic column headers to use `freq_table()` with `select()`.
- The function returns a proportion by default instead of a percent.
  - Returning a proportion instead of a percent allows for short column headings and we won't have to convert it back to a proportion later to calculate confidence intervals.
  - We can add a `percent = FALSE` argument that users who want a percentage can adjust.

### Two-way table

```
df |> 
  group_by(sex) |>
  freq_tbl(diabetes)
```

will return:

|sex      | diabetes    | n  | n_group    | prop_group |
|---------|-------------|----|------------|------------|
| female  | no          | 3  | 10         | 0.30       |
| female  | yes         | 7  | 10         | 0.70       |
| male    | no          | 5  | 10         | 0.50       |
| male    | yes         | 5  | 10         | 0.50       |

Where `prop_group` = Within each level of the `group_by()` column(s), the proportion of rows containing each value of the `freq_tbl()` column (i.e., the column passed to the `freq_tbl()` function).

**Notice**:
- Same as above, plus it works with `group_by()`.
- Using `df |> freq_tbl(sex, diabetes)` will return an informative error.
- The returned value doesn't include an overall proportion by default. When was the last time I actually needed an overall proportion?
  - We can add an `overall = FALSE` argument that users who want an overall percentage can adjust.

### N-way tables

```
df |> 
  group_by(sex, age) |>
  freq_tbl(diabetes)
```

will return:

|sex      | age   | diabetes    | n  |  n_group   | prop_group |
|---------|-------|-------------|----|------------|------------|
| female  | young | no          | 1  | 4          | 0.25       |
| female  | young | yes         | 3  | 4          | 0.75       |
| female  | old   | no          | 2  | 6          | 0.33       |
| female  | old   | yes         | 4  | 6          | 0.67       |
| male    | young | no          | 2  | 4          | 0.50       |
| male    | young | yes         | 2  | 4          | 0.50       |
| male    | old   | no          | 3  | 6          | 0.50       |
| male    | old   | yes         | 3  | 6          | 0.50       |

**Notice**:
- We don't add any new columns. The point is to calculate the n and proportion within levels of the grouping variables. That is all the `freq_tbl()` function is intended to do.

### Other thoughts

- Can we use color to make the output easier to read?
- Should we create an option to output the results as flextable?

#### Missing values

Don't use:

```
df |> 
  group_by(sex) |>
  freq_tbl(diabetes, na.rm = TRUE)
```

Use `filter()` instead (more explicit and "do one thing"): 

```
df |> 
  filter(!is.na(sex) & !is.na(diabetes)) |>
  group_by(sex) |>
  freq_tbl(diabetes)
```

## Updates to `freq_table()`

### Change default output from percentages to proportions

- Returning a proportion instead of a percent allows for short column headings and we won't have to convert it back to a proportion later to calculate confidence intervals.
  - We can add a `percent = FALSE` argument that users who want a percentage can adjust.

### More compact results

The `freq_table()` function currently returns output that is more verbose than is typically needed. Specifically: 
- The generic column headers (i.e., "var" and "cat").
  - These are great for programming, but create extra columns that are typically not needed for interactive data analysis.
- The statistics that aren't generally needed (e.g., the standard error and critical values for test statistics).
This can make it difficult for users to get the information they actually need. 

So, we will make the _default_ output much more compact and add parameters that users can adjust. Keeping in mind that we also intend to implement a new `freq_tbl()` function that is also much more succinct. 

Currently, 

```
mtcars |> 
  freq_table(cyl, am)
```

Returns:

```
  row_var row_cat col_var col_cat     n n_row n_total percent_total se_total t_crit_total lcl_total ucl_total percent_row se_row t_crit_row lcl_row ucl_row
  <chr>   <chr>   <chr>   <chr>   <int> <int>   <int>         <dbl>    <dbl>        <dbl>     <dbl>     <dbl>       <dbl>  <dbl>      <dbl>   <dbl>   <dbl>
1 cyl     4       am      0           3    11      32          9.38     5.24         2.04      2.86      26.7        27.3  14.1        2.04    8.10    61.5
2 cyl     4       am      1           8    11      32         25        7.78         2.04     12.5       43.7        72.7  14.1        2.04   38.5     91.9
3 cyl     6       am      0           4     7      32         12.5      5.94         2.04      4.51      30.2        57.1  20.2        2.04   19.9     87.8
4 cyl     6       am      1           3     7      32          9.38     5.24         2.04      2.86      26.7        42.9  20.2        2.04   12.2     80.1
5 cyl     8       am      0          12    14      32         37.5      8.70         2.04     22.0       56.1        85.7   9.71       2.04   54.4     96.8
6 cyl     8       am      1           2    14      32          6.25     4.35         2.04      1.45      23.2        14.3   9.71       2.04    3.20    45.6
```

That's a lot!! And if the user is using `freq_table()` as part of a larger pipeline of analysis or results table generation, then they may need it all. However, most users won't need all of this information most of the time. Therefore, the default results will look like this:

| cyl      | am          | n   | n_group    | prop_group | lcl_group | ucl_group |
|----------|-------------|-----|------------|------------|-----------|-----------|
| 4        | 0           | 3   | 11         | 0.273      | 0.081     | 0.615     |
| 4        | 1           | 8   | 11         | 0.727      | 0.385     | 0.919     |
| 6        | 0           | 4   | 7          | 0.571      | 0.199     | 0.878     |
| 6        | 1           | 3   | 7          | 0.429      | 0.122     | 0.801     |
| 8        | 0           | 12  | 14         | 0.857      | 0.544     | 0.968     |
| 8        | 1           | 2   | 14         | 0.143      | 0.032     | 0.456     |

Where: 
- `n_group` = The total number of observations in each combination of the `group_by()` columns, across all outcome categories; this is the denominator for `prop_group`.
- `prop_group` = Within each level of the `group_by()` column(s), the proportion of rows containing each value of the `freq_tbl()` column (i.e., the column passed to the `freq_tbl()` function).

This tries to strike a balance between making needed information easy to glean from the table, while also providing more information that `freq_tbl()` provides.
- By default, the `freq_tbl()` function returns the [grouped] count and proportion only.
- By default, the `freq_table()` function adds the [grouped] confidence intervals.
  - There are no "overall" n, proportion, or confidence intervals by default because they are so rarely of interest to our users. However, they can easily be added by changing the `overall = FALSE` argument to `TRUE`.
  - Additionally, users can opt to return standard errors and critical values of test statistics by changing the `se = FALSE` argument to `TRUE` and the `critical_value = FALSE` argument to `TRUE` respectively.

Additionally, notice that:
- We save space by putting variable names in the column headers by default (more on this below).

### More intuitive column headers

Currently, 

```
mtcars |> 
  freq_table(cyl, am)
```

Returns (stats truncated because they are unimportant):

```
  row_var row_cat col_var col_cat     n 
  <chr>   <chr>   <chr>   <chr>   <int> 
1 cyl     4       am      0           3 
2 cyl     4       am      1           8 
3 cyl     6       am      0           4 
4 cyl     6       am      1           3 
5 cyl     8       am      0          12 
6 cyl     8       am      1           2 
```

Notice:
- Each analysis variable creates two administrative columns. One to contain the column name (i.e., `row_var` and `col_var`) and one to contain the column level value (i.e., `row_cat` and `col_cat`).
- As stated above, this makes the table unnecessarily verbose for most interactive analysis scenarios.
- However, this behavior is _helpful_ when programming with `freq_table()`. Specifically, 
  - When writing functions that use `freq_table()` the column names aren't dependent on the name of the column passed to `freq_table()`.
  - When "stacking" `freq_table()` results to create tables of descriptive statistics, a simple `bind_rows()` will do the trick.
- Therefore, we will add a `generic_col_names = FALSE` argument that users can adjust to "TRUE" if they want generic column headers instead.

So, this code (notice `group_by()`, more on this below):

```
mtcars |> 
  group_by(cyl) |> 
  freq_table(am)
```

Will return by default:

| cyl      | am          | n   | n_group    | prop_group | lcl_group | ucl_group |
|----------|-------------|-----|------------|------------|-----------|-----------|
| 4        | 0           | 3   | 11         | 0.273      | 0.081     | 0.615     |
| 4        | 1           | 8   | 11         | 0.727      | 0.385     | 0.919     |
| 6        | 0           | 4   | 7          | 0.571      | 0.199     | 0.878     |
| 6        | 1           | 3   | 7          | 0.429      | 0.122     | 0.801     |
| 8        | 0           | 12  | 14         | 0.857      | 0.544     | 0.968     |
| 8        | 1           | 2   | 14         | 0.143      | 0.032     | 0.456     |


However, this code:

```
mtcars |> 
  group_by(cyl) |> 
  freq_table(am, generic_col_names = TRUE)
```

Will return:

| group_01_col | group_01_cat | col  | cat | n   | n_group    | prop_group | lcl_group | ucl_group |
|--------------|--------------|------|-----|-----|------------|------------|-----------|-----------|
| cyl          | 4            | am   | 0   | 3   | 11         | 0.273      | 0.081     | 0.615     |
| cyl          | 4            | am   | 1   | 8   | 11         | 0.727      | 0.385     | 0.919     |
| cyl          | 6            | am   | 0   | 4   | 7          | 0.571      | 0.199     | 0.878     |
| cyl          | 6            | am   | 1   | 3   | 7          | 0.429      | 0.122     | 0.801     |
| cyl          | 8            | am   | 0   | 12  | 14         | 0.857      | 0.544     | 0.968     |
| cyl          | 8            | am   | 1   | 2   | 14         | 0.143      | 0.032     | 0.456     |

Where: 
- `group_01_col` = The name of the first column passed to the `group_by()` function. 
  - When multiple columns are passed to the `group_by()` function, then columns for `group_02_col` through `group_0N_col` will be created.
  - The decision to change the headers from `row_var` to `group_01_col` was deliberate. When the values aren't being presented in a crosstab format, the meaning of `row` vs `col` can become ambiguous, or even confusing. We hope that the `group_0N` nomenclature will be more self-evident because it maps directly back to the code that created the results. 
- `group_01_cat` = Contains the levels (categories) of the first column passed to the `group_by()` function.
  - When multiple columns are passed to the `group_by()` function, then columns for `group_02_cat` through `group_0N_cat` will be created.
- `col` = The name of the column passed to the `freq_table()` function. This column is the primary target of the analysis.
- `cat` = Contains the levels (categories) of the column passed to the `freq_table()` function.
- `n_group` = The total number of observations in each combination of the `group_by()` columns, across all outcome categories; this is the denominator for `prop_group`.
- `prop_group` = Within each level of the `group_by()` column(s), the proportion of rows containing each value of the `freq_tbl()` column (i.e., the column passed to the `freq_tbl()` function).

### Work with group_by()

As described above with `freq_tbl()`, `freq_table()` will now work with `group_by()`. This is done for the following reasons.
- That better fits the 'each function does one thing" paradigm of programming.
- The `mean_tables()` function works with `group_by()`. I would like to have as much continuity as possible between `freqtables` and `meantables`.
- Many users may assume that it works with `group_by()`.
- It will make more sense when rename the results columns from `row_var` to `group_01_col`.

This also means that `freq_table()` will start throwing an error if users pass more than one column name. For example:

```
mtcars |> 
  freq_table(cyl, am)
```
Will return a message like: 

```
"Passing more than one column name to the freq_table function is deprecated. Please use the dplyr::group_by() function to perform grouped analyses. For example, use `mtcars |> group_by(cyl) |> freq_table(am)` instead of `mtcars |> freq_table(cyl, am)`."
```


## Create a freq_tables() (with an S) function

- I'm not 100% sure about this one yet.
- This function would allow the user to pass more than one outcome variable. It would not return a larger table than one outcome variable. It would return multiple tables -- perhaps in the form of a list or nested data frame.
- The intent is not to use this instead of the `tabler` package. Rather, it is just a convenience option for users. The `tabler` package will also be more general. 

## Examples of desired output for freq_tables()

The code:

```
df |> 
  freq_tables(sex, age)
```

Would return a nested data frame:

|col  | freq_table             | 
|-----|------------------------|
| sex | <data.frame [32 × 11]> | 
| age | <data.frame [32 × 11]> | 

Where each nested data frame would look like this by default:

| sex    | n   | prop | lcl  | ucl  |
|--------|-----|------|------|------|
| female | 5   | 0.50 | 0.30 | 0.70 |
| male   | 5   | 0.50 | 0.30 | 0.70 |

| age   | n   | prop | lcl  | ucl  |
|-------|-----|------|------|------|
| young | 8   | 0.40 | 0.20 | 0.60 |
| old   | 12  | 0.60 | 0.40 | 0.80 |

Then, we can access the tables with `purrr` or by unnesting them.


## Create functions for creating and working with contingency tables

### freq_xtab()

```
df |>
  freq_xtab(exposure, outcome)
```

Creates a matrix:

```
        Outcome
Exposure Yes No Sum
     Yes   3  2   5
     No    3  2   5
     Sum   6  4  10
```

Which is essentially this code under the hood:

```
# Create a contingency table called matrix_ct
matrix_ct <- matrix(
  c(a = 3, b = 2, c = 3, d = 2),
  ncol = 2,
  byrow = TRUE
)

# Assign row and column labels to matrix_ct
dimnames(matrix_ct) <- list(
  Exposure = c("Yes", "No"), # Row names
  Outcome  = c("Yes", "No")  # Then column names
)

# Create a contingency table called matrix_ct_margins
# It is the matrix_ct with marginal totals added.
matrix_ct_margins <- addmargins(matrix_ct)
```

And

```
df |>
  group_by(group) |>
  freq_xtab(exposure, outcome)
```

Would create an array of matrices.

We could also add functions for:
- `incidence_proportion()`
- `incidence_proportion_ratio()`
- `odds()`
- `odds_ratio()`
- confidence intervals
- `interpret()`
- p-value curves
