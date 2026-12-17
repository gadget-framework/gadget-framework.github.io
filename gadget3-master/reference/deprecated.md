# Deprecated gadget3 functions

These functions are deprecated, and will be removed in a future version.

## Usage

``` r
g3a_renewal_vonb(
        Linf = g3_parameterized('Linf', value = 1, by_stock = by_stock),
        K = g3_parameterized('K', value = 1, by_stock = by_stock),
        recl = g3_parameterized('recl', by_stock = by_stock),
        recage = g3_parameterized('recage', by_stock = FALSE, optimise = FALSE),
        by_stock = TRUE)
```

## Arguments

- Linf,K,recl,recage,by_stock:

  See
  [`g3a_renewal_vonb_recl`](https://gadget-framework.github.io/gadget3/dev/reference/action_renewal.md)

## Details

- `g3a_renewal_vonb`:

  Use
  [`g3a_renewal_vonb_recl`](https://gadget-framework.github.io/gadget3/dev/reference/action_renewal.md)
  instead.
