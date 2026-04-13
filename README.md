# min-testthat
A testthat implementation with no dependencies

normally in a package using testthat, you see

```
library(testthat)
test_check("my_package")
```

then your package picks up all these dependencies with R CMD check (which downloads all `Suggests` packages:

```
Depends:
    R (>= 4.1.0)
Imports:
    brio (>= 1.1.5),
    callr (>= 3.7.6),
    cli (>= 3.6.5),
    desc (>= 1.4.3),
    evaluate (>= 1.0.4),
    jsonlite (>= 2.0.0),
    lifecycle (>= 1.0.4),
    magrittr (>= 2.0.3),
    methods,
    pkgload (>= 1.4.0),
    praise (>= 1.0.0),
    processx (>= 3.8.6),
    ps (>= 1.9.1),
    R6 (>= 2.6.1),
    rlang (>= 1.1.6),
    utils,
    waldo (>= 0.6.2),
    withr (>= 3.0.2)
Suggests:
    covr,
    curl (>= 0.9.5),
    diffviewer (>= 0.1.0),
    digest (>= 0.6.33),
    gh,
    knitr,
    otel,
    otelsdk,
    rmarkdown,
    rstudioapi,
    S7,
    shiny,
    usethis,
    vctrs (>= 0.7.0),
    xml2
```

I would like to chage that to:

```
if (requireNamespace("testthat")) {
  test_check("my_package")
} else if (requireNamespace("min-testthat")) {
  test_check("my_package")
} else {
  stop("testthat and min-testthat are not available")
}
```

Then I would like to move `testthat` to `Enhances` to stop `my_package` from depending on all the `testthat` dependencies

```
Depends:
Imports:
Suggests: min-testthat
Enhances: testthat
```
