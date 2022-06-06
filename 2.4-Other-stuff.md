## 2.4.1 `as_function()`

*No* files to be templated in.

### Tasks

1. To `seasons_intermediate()` add:

   ```r
   # accept purrr-style anonymous functions
   fn_points_per_win <- rlang::as_function(fn_points_per_win)
   ```

1. add documentation, tests

### Results

- We can use purrr-style anonymous functions as arguments.
- `R CMD CHECK` happy

## 2.4.2 Creating S3 class using {vctrs}

Files to be templated in:

- `R/result.R`
- `tests/testthat/test-result.R`

### Tasks

1. This will likely be an instructor-led walkthrough, as our brains will be fried by this point.

### Results

- We can show win/loss/draw results in a tibble.
- `R CMD CHECK` happy
