## 2.3.1 Pass the dots

*No* files to be templated in.

### Tasks

- exercise: 
 - add `...` to formals of `uss_get_matches()`
 - use `...` in `dplyr::filter()` for resuts
 - add to documentation (`#' @inheritParams dplyr::filter`)
 - add to test

### Result

- we can pass `dplyr::filter()` expressions to `uss_get_matches()`, it will filter the results.
- `R CMD CHECK` will be happy.

## 2.3.2 Use the pronouns

- `R/teams-matches.R`
- `tests/testthat/test-teams-matches.R`

### Tasks

- walk through code, tests
- `usethis::use_import_from("rlang", ".env")`
- in `make_teams_matches()`:

  ```r
  at_home <- FALSE
  teams_matches_visitor <-
    data_matches |>
    dplyr::rename(
      team = "visitor",
      opponent = "home",
      goals_against = "goals_home",
      goals_for = "goals_visitor"
    ) |>
    dplyr::mutate(at_home = .env$at_home)
  ```

### Result

- we have some contrived code
- `R CMD CHECK` will be happy.

## 2.3.3 Splice `!!!`

*No* files to be templated in.

### Tasks

- in `make_teams_matches()`:

  ```r
  # do this also with teams_matches_home
  teams_matches_visitor <-
    data_matches |>
    dplyr::rename(!!!rename_visitor()) |>
    dplyr::mutate(at_home = .env$at_home)
  ```

### Result

- we have cleaner code
- `R CMD CHECK` will be happy.

## 2.3.4 Naming new columns

*No* files to be templated in.

### Tasks

- in `make_teams_matches()`:

  ```r
  name_of_at_home <- "at_home"
  at_home <- FALSE
  teams_matches_visitor <-
    data_matches |>
    dplyr::rename(!!!rename_visitor()) |>
    dplyr::mutate("{name_of_at_home}" := .env$at_home)
  ```

### Result

- we have some very contrived code
- `R CMD CHECK` will be happy.

## 2.3.5 `across()`

### Tasks

### Result

## 2.3.6 Exercise

### Tasks

### Result

## 2.3.7 Curly-Curly

### Tasks

### Result
