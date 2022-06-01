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

- `ussie_package.R`
- `matches.R`

And one file in `tests/testthat`:

- `test-matches.R`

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

- `R/