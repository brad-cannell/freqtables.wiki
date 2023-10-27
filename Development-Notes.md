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

## Examples of desired output

```
df |> 
  freq_tbl(sex)
```

will return:

| sex    | n  | prop |
|--------|----|------|
| female | 10 | 0.50 |
| male   | 10 | 0.50 |

**Notice**:
- This is `freq_tbl()`, not `freq_table()`.
- The variable name in the column header. 
  - This behavior makes the output more compact and easy to read.
  - However, this behavior also makes programming tables of results more difficult because they don't naturally row bind together.
  - Possible solution: have a `compact` argument that defaults to `TRUE` or something like that. Or, use `freq_table()` with `select()` for programming larger tables.

```
df |> 
  group_by(
  freq_tbl(sex)
```

will return:

| sex    | n  | prop |
|--------|----|------|
| female | 10 | 0.50 |
| female | 10 | 0.50 |

**Notice**:
- Same as above, plus it works with `group_by()`.


# Find a place for it later

- Use prop by default instead of percent. Its a shorter column heading and its easy to convert to percent later if I need to.

