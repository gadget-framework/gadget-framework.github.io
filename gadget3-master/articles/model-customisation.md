# Model customisation

TODO:

To change this we can call
[`g3_parameterized()`](https://gadget-framework.github.io/gadget3/dev/reference/params.md)
ourself with different parameters:

``` r

attr(suppressWarnings(g3_to_tmb(list(
    g3a_naturalmortality(
        fish,
        g3a_naturalmortality_exp(g3_parameterized("M", by_stock = TRUE, by_age = FALSE)))
    ))), 'parameter_template')
```
