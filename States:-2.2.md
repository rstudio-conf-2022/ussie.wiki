## 2.2.1

Files to be templated in:

- `R/validate.R`
- `tests/testthat/test-validate.R`

### Tasks

1. exercise:
   - `tests/testthat/test-get-matches.R`: uncomment `expect_error()`
   - see that the test fails
   - `R/get-matches.R`: add call to `rlang::arg_match()` for `country`
   - see that all tests pass
1. `usethis::use_package("cli")`
1. `R/validate.R`: walk through `validate_data_frame()`
1. `tests/testthat/test-validate.R`: uncomment `expect_snapshot_error()`, show what happens when snapshot is created, changes
1. exercise:
   - `R/validate.R`: fill out `validate_cols()` progressively. 
   - `tests/testthat/test-validate.R`: In tests for `validate_cols()`:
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

1. `usethis::use_package("withr")`
1. `tests/testthat/test-validate.R` show that partial matching on `$` is not noted.
1. Add `local_warn_partial_match()` to the top of each test block.
1. See that it catches partial matches.

### Result

- we have two new internal functions: `validate_data_frame()` and `validate_cols()`.
- `R CMD CHECK` will be happy.

## 2.2.3

*No* files to be templated in. 

👈 note for Ian: we are here in the branch-building process

### Tasks

1. Add validate-functions to `uss_make_matches()`, `uss_get_matches()`.
1. Fortify testing:
   - Add error tests for `uss_make_matches()`, `uss_get_matches()`.
   - Add snapshot tests for `uss_make_matches()`.

### Result

- more-robust testing
- `R CMD CHECK` will be happy