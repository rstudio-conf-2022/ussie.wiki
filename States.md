This is a way for Ian to keep track of the states for day 2 of the workshop.

For Ian's purposes a *state* refers to:

- files in the `R` directory
- files in the `tests/testthat` directory
- the `Imports` and `Suggests` entries in the `DESCRIPTION` file

These files, 👆, can be summoned using `btt22::btt_reset()`, but hopefully no-one will need to do so.

A *state* also refers to a set of files that will be templated into the `R` and `tests/testthat` directories; you can use `btt22::btt_get()` to get these files.

Both of these functions take a single argument, `state`. You can get the available states using `btt22::btt_state()`.


## 2.1.1

This is the initial state for the functions day. 

We have two files in `R`:

Files:

- `R/ussie_package.R`
- `R/matches.R`
- `tests/testthat/test-matches.R`

In `DESCRIPTION`:

```
Imports: 
    dplyr,
    tibble
Suggests:
    engsoccerdata,
    conflicted,
    knitr,
    rmarkdown,
    roxygen2,
    testthat (>= 3.0.0)
```

### Tasks

1. `usethis::use_package("rlang")`
1. `usethis::use_import_from("rlang", ".data")`
1. add `.data` pronoun, as needed, to `uss_get_matches()` in `matches.R`

### Result

`R CMD CHECK` will be happy.

## 2.1.2

We have some files to be templated in:

- `R/columns.R`
- `R/get-matches.R`
- `tests/testthat/test-get-matches.R`

### Tasks

1. `usethis::use_package("engsoccerdata")` (import rather than suggest)
1. run `devtools::check()`, we get a `NOTE`
1. `btt22::btt_get("2.1.2")`, see that `devtools::check()` is almost happy (🤔: using R 4.2.0, I don't get a note)
1. `usethis::use_package("utils")` (maybe this is not necessary, see 👆)
1. see that `devtools::check()` is happy (maybe this is not necessary, see 👆)
1. go through new code, why we have to use these tricks
1. exercise:
 - use function from `columns.R` in `test-matches.R` 
 - write up `uss_countries()` and `uss_get_matches()` in vignette

### Result

- we have two new functions: `uss_countries()` and `uss_get_matches()`.
- `R CMD CHECK` will be happy.

## 2.2.1

Files to be templated in:

- `R/validate.R`
- `tests/testthat/test-validate.R`

### Tasks

1. walk through `validate_data_frame()`
1. uncomment `expect_snapshot_error()`, show what happens when snapshot is created, changes
1. exercise:
- fill out `validate_cols()` progressively. In tests for `validate_cols()`:
 - uncomment `expect_error()`
 - uncomment `expect_identical()` calls for components of error object
 - uncomment snapshot
 - add test for return value

### Result

- we have two new internal functions: `validate_data_frame()` and `validate_cols()`.
- `R CMD CHECK` will be happy.

## 2.2.2

Files to be templated in:

- `R/utils-testing.R`

### Tasks

1. In `test-validate.R` show that partial matching on `$` is not noted.
1. Add `local_warn_partial_match()` to the top of each test block.
1. See that it catches partial matches.

### Result

- we have two new internal functions: `validate_data_frame()` and `validate_cols()`.
- `R CMD CHECK` will be happy.

## 2.2.3

*No* files to be templated in.

### Tasks

1. Add validate-functions to `uss_make_matches()`, `uss_get_matches()`.
1. Fortify testing:
  - Add error tests for `uss_make_matches()`, `uss_get_matches()`.
  - Add snapshot tests for `uss_make_matches()`.