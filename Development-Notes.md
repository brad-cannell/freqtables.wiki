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
  - This will return a count and proportion only.

## Examples of desired output for freq_tbl()

### One-way table

```
df |> 
  freq_tbl(diabetes)
```

will return:

| diabetes | n  | prop |
|----------|----|------|
| no       | 10 | 0.50 |
| yes      | 10 | 0.50 |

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

|sex      | diabetes    | n  | prop_group |
|---------|-------------|----|------------|
| female  | no          | 3  | 0.30       |
| female  | yes         | 7  | 0.70       |
| male    | no          | 5  | 0.50       |
| male    | yes         | 5  | 0.50       |

**Notice**:
- Same as above, plus it works with `group_by()`.
- Using `df |> freq_tbl(sex, diabetes)` will return an informative error.
- The returned value doesn't include an overall proportion by default. When was the last time I actually needed an overall proportion?
  - We can add an `overall = FALSE` argument that users who want an overall percentage can adjust.

### N-way tables

### Two-way table

```
df |> 
  group_by(sex, age_group) |>
  freq_tbl(diabetes)
```

will return:

|sex      | age_group | diabetes    | n  | prop_group |
|---------|-----------|-------------|----|------------|
| female  | young     | no          | 1  | 0.25       |
| female  | young     | yes         | 3  | 0.75       |
| female  | old       | no          | 2  | 0.33       |
| female  | old       | yes         | 4  | 0.66       |
| male    | young     | no          | 2  | 0.50       |
| male    | young     | yes         | 2  | 0.50       |
| male    | old       | no          | 3  | 0.50       |
| male    | old       | yes         | 3  | 0.50       |

**Notice**:
- We don't add any new columns. The point is to calculate the n and proportion withing levels of the grouping variables. That is all the `freq_tbl()` function is intended to do.

### Other thoughts

- Can we use color to make the output easier to read?
- Should we create an option to output the results as flextable?



# Find a place for it later

- Placeholder
