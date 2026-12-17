# Gadget3 predation actions

Add predation to a g3 model

## Usage

``` r
g3a_predate_catchability_totalfleet(E)

g3a_predate_catchability_numberfleet(E)

g3a_predate_catchability_linearfleet(E)

g3a_predate_catchability_project(
    quota_f = NULL,
    landings_f = NULL,
    interim_f = g3_parameterized("quota.interim", value = 0,
        by_predator = TRUE, by_step = TRUE),
    quota_prop = g3_parameterized("quota.prop", by_predator = TRUE, value = 1),
    cons_step = g3_parameterized("cons.step", by_predator = TRUE, by_step = TRUE,
        value = quote( step_lengths / 12.0 )),
    interim_unit = unit,
    unit = c("biomass", "biomass-year", "harvest-rate", "harvest-rate-year",
             "individuals", "individuals-year") )

g3a_predate_catchability_effortfleet(catchability_fs, E)

g3a_predate_catchability_quotafleet(quota_table, E,
                                    sum_stocks = list(),
                                    recalc_f = NULL)

g3a_predate_maxconsumption(
        m0 = g3_parameterized('consumption.m0', value = 1,
            by_predator = TRUE, optimise = FALSE),
        m1 = g3_parameterized('consumption.m1', value = 0,
            by_predator = TRUE, optimise = FALSE),
        m2 = g3_parameterized('consumption.m2', value = 0,
            by_predator = TRUE, optimise = FALSE),
        m3 = g3_parameterized('consumption.m3', value = 0,
            by_predator = TRUE, optimise = FALSE),
        temperature = 0 )

g3a_predate_catchability_predator(
        prey_preferences = 1,
        energycontent = g3_parameterized('energycontent', value = 1,
            by_stock = by_stock, optimise = FALSE),
        half_feeding_f = g3_parameterized('halffeeding',
            by_predator = by_predator, optimise = FALSE),
        max_consumption = g3a_predate_maxconsumption(temperature = temperature),
        temperature = 0,
        by_predator = TRUE,
        by_stock = TRUE )

g3a_predate(
        predstock,
        prey_stocks,
        suitabilities,
        catchability_f,
        overconsumption_f = quote( dif_pmin(stock__consratio, 0.95, 1e3) ),
        run_f = ~TRUE,
        run_at = g3_action_order$predate )

# NB: Deprecated interface, use g3a_predate()
g3a_predate_fleet(fleet_stock, prey_stocks, suitabilities, catchability_f,
    overconsumption_f = quote( dif_pmin(stock__consratio, 0.95, 1e3) ),
    run_f = ~TRUE, run_at = g3_action_order$predate)

# NB: Deprecated interface, use g3a_predate() with g3a_predate_catchability_totalfleet
g3a_predate_totalfleet(fleet_stock, prey_stocks, suitabilities, amount_f,
    overconsumption_f = quote( dif_pmin(stock__consratio, 0.95, 1e3) ),
    run_f = ~TRUE, run_at = g3_action_order$predate)
```

## Arguments

- predstock, fleet_stock:

  [`g3_stock`](https://gadget-framework.github.io/gadget3/dev/reference/stock.md)
  that describes the harvesting predators/fleet, or a list of
  [`g3_stock`](https://gadget-framework.github.io/gadget3/dev/reference/stock.md)
  objects, in which case `g3a_predate` will be run for each in turn.

- prey_stocks:

  List of
  [`g3_stock`](https://gadget-framework.github.io/gadget3/dev/reference/stock.md)s
  that maturing `stock` should move into.

- suitabilities:

  Either a list of stock names to
  [formula](https://rdrr.io/r/stats/formula.html) objects, with an
  optional unnamed default option, or a
  [formula](https://rdrr.io/r/stats/formula.html) object (which is
  always used).

  Each [formula](https://rdrr.io/r/stats/formula.html) should define
  suitability of a stock, for example by using
  [`g3_suitability_exponentiall50`](https://gadget-framework.github.io/gadget3/dev/reference/suitability.md).

- catchability_f:

  A list of [formula](https://rdrr.io/r/stats/formula.html)s generated
  by one of the `g3a_predate_catchability_*` functions, which define the
  total biomass a fleet is able to catch.

- E, landings_f:

  A [formula](https://rdrr.io/r/stats/formula.html) defining total catch
  a fleet can harvest at the current time/area (totalfleet/numberfleet),
  or a scaling factor used to define the stock caught
  (linearfleet/effortfleet/quotafleet).

- quota_f:

  A per-year quota for use during projection time periods, or for the
  whole model if `landings_f` is `NULL`. Generally, this will be
  produced by
  [`g3_quota`](https://gadget-framework.github.io/gadget3/dev/reference/quota.md).

- interim_f:

  A [formula](https://rdrr.io/r/stats/formula.html) used to determine
  catch in the gap between landings data & a quota calculated from
  projections.

- quota_prop:

  A quota can apply to multiple fleets, in which case use this parameter
  to assign the proportion of quota available to the current fleet. Note
  that ideally all `quota_prop` values sum to 1, but this doesn't have
  to be the case (e.g. over/under-utilisation of quotas).

- cons_step:

  The proportion of the per-year quota that is used in each step. As
  with `quota_prop` ideally all values sum to 1.

- unit, interim_unit:

  The unit that `landings_f` / `interim_f` is provided in. "biomass",
  "effort", "individuals" are equivalent to totalfleet / linearfleet &
  numberfleet respectively. (the default quota functions supply their
  own unit via. an attribute).

- catchability_fs:

  Either a list of stock names to
  [formula](https://rdrr.io/r/stats/formula.html) objects, with an
  optional unnamed default option, or a
  [formula](https://rdrr.io/r/stats/formula.html) object (which is
  always used).

- quota_table:

  A data.frame with 'biomass' and 'quota' columns, 'biomass' a numeric
  column, an upper bound for total biomass amount, the final value
  always being `Inf`. 'quota' being a list of
  [`formula`](https://rdrr.io/r/stats/formula.html)s, defining the quota
  for each, e.g. with
  [`g3_parameterized`](https://gadget-framework.github.io/gadget3/dev/reference/params.md).

- sum_stocks:

  Either a list of
  [g3_stock](https://gadget-framework.github.io/gadget3/dev/reference/stock.md)
  objects to sum when choosing a value from `quote_table`, or `NULL`, in
  which case choose the quota based on the current prey.

- recalc_f:

  A [formula](https://rdrr.io/r/stats/formula.html) denoting when to
  recalculate the current quota. For example `~cur_step == 1` will
  ensure the quota is only recalculated at the beginning of the year.

- amount_f:

  Equivalent to `E` passed to g3a_predate_catchability_totalfleet.

- prey_preferences:

  Either 1, indicating a Type II functional response, or \>1 for a Type
  III functional response. Either a list of stock names to numbers, with
  an optional unnamed default option, or a single number to be used for
  all stocks.

- energycontent:

  A [formula](https://rdrr.io/r/stats/formula.html) object for the
  energy content of the current prey, in in kilojoules per kilogram.

- half_feeding_f:

  The biomass of prey required to allow the predator to consume prey at
  half the maximum consumption level.

- max_consumption:

  A [formula](https://rdrr.io/r/stats/formula.html) for maximum
  consumption of the predator, in kilojoules per month. Generally
  generated by `g3a_predate_maxconsumption`

- m0, m1, m2, m3:

  Parameters for maximum possible consumption formula, see below.

- temperature:

  A [formula](https://rdrr.io/r/stats/formula.html) object for the
  current temperature, probably generated by
  [`g3_timeareadata`](https://gadget-framework.github.io/gadget3/dev/reference/timedata.md).

- overconsumption_f:

  Overconsumption rule, a formula that should cap all values in
  `stock__consratio` to \<= 95

- by_stock:

  Change the default parameterisation (e.g. to be by 'species'), see
  [`g3_parameterized`](https://gadget-framework.github.io/gadget3/dev/reference/params.md).

- by_predator:

  Change the default parameterisation (e.g. to be by 'species'), see
  [`g3_parameterized`](https://gadget-framework.github.io/gadget3/dev/reference/params.md).

- run_f:

  [formula](https://rdrr.io/r/stats/formula.html) specifying a condition
  for running this action, default always runs.

- run_at:

  Integer order that actions will be run within model, see
  [`g3_action_order`](https://gadget-framework.github.io/gadget3/dev/reference/action_order.md).

## Details

`g3a_predate` will, given a
[`g3_fleet`](https://gadget-framework.github.io/gadget3/dev/reference/stock.md)
"predator" and a set of
[`g3_stock`](https://gadget-framework.github.io/gadget3/dev/reference/stock.md)
preys, add predation into a model. The behaviour is driven by 2
parameters:

- `suitabilities`:

  Defines a predator's preference within a prey stock, normally one of
  the suitability functions, e.g.
  [`g3_suitability_exponentiall50`](https://gadget-framework.github.io/gadget3/dev/reference/suitability.md)

- `catchability_f`:

  Defines a predator's overall requirements, set with one of the
  catchability functions, e.g. `g3a_predate_catchability_totalfleet`

For the definition of each catchability function, see the values section
below.

### Details for custom actions

The actions will define the following stock instance variables for each
given `fleet_stock` and `prey_stock`:

- `(predstock)__totalsuit`:

  Total suitable prey for (predstock), i.e. \\ \sum\_{\it preys}^p
  \sum\_{\it lengths}^l F\_{pl}\\

- `prey_stock__suit_fleet_stock`:

  Suitability of (prey_stock) for (fleet_stock), i.e. \\ F\_{pl} \\

- `(predstock)_(prey_stock)__cons`:

  Biomass of (prey_stock) caught by (predstock), by predator & prey
  dimensions

- `prey_stock__totalpredate`:

  Biomass of total consumed (prey_stock), in a prey array

- `prey_stock__consratio`:

  Ratio of prey_stock\_\_totalpredate / (current biomass), capped by
  `overconsumption_f`

In addition, `g3a_predate_fleet` will generate
`prey_stock__predby_predstock`, Biomass of (prey_stock) caught by
(fleet_stock), in a prey array, for compatibility with older models. It
is otherwise identical to `g3a_predate`.

A model can have any number of `g3a_predate_*` actions, so long as the
calling arguments are different. For instance, `run_f = ~age == 5` and
`run_f = ~age == 7`.

## Value

### g3a_predate_catchability_totalfleet

[formula](https://rdrr.io/r/stats/formula.html) objects that define a
fleet's desired catch by total biomass (e.g. landings data): \$\$
F\_{pl} = S N\_{pl} W\_{pl} \$\$ \$\$ C\_{pl} = \frac{E
F\_{pl}}{\displaystyle \sum\_{\it preys}^p \sum\_{\it lengths}^l
F\_{pl}} \$\$

- \\S\\:

  Suitability form `suitabilities` argument

- \\E\\:

  `E` argument, biomass caught by fleet. Generally a
  [`g3_timeareadata`](https://gadget-framework.github.io/gadget3/dev/reference/timedata.md)
  table containing landings data, with year/step/area/weight columns

- \\N\_{pl}\\:

  Number of prey in length cell for prey \\p\\, length \\l\\

- \\W\_{pl}\\:

  Mean weight of prey in length cell for prey \\p\\, length \\l\\

### g3a_predate_catchability_numberfleet

[formula](https://rdrr.io/r/stats/formula.html) objects that define a
fleet's desired catch by total number of stock landed (individuals, not
biomass): \$\$ F\_{pl} = S N\_{pl} \$\$ \$\$ C\_{pl} = \frac{E F\_{pl}
W\_{pl}}{\displaystyle \sum\_{\it preys}^p \sum\_{\it lengths}^l
F\_{pl}} \$\$

- \\S\\:

  Suitability form `suitabilities` argument

- \\E\\:

  `E` argument, numbers caught by fleet. Generally a
  [`g3_timeareadata`](https://gadget-framework.github.io/gadget3/dev/reference/timedata.md)
  table containing landings data, or a constant quota

- \\N\_{pl}\\:

  Number of prey in length cell for prey \\p\\, length \\l\\

- \\W\_{pl}\\:

  Mean weight of prey in length cell for prey \\p\\, length \\l\\

### g3a_predate_catchability_linearfleet

[formula](https://rdrr.io/r/stats/formula.html) objects that define a
linear relationship between desired catch and available biomass: \$\$
F\_{pl} = S N\_{pl} W\_{pl} \$\$ \$\$ C\_{pl} = E \Delta t F\_{pl} \$\$

- \\S\\:

  Suitability form `suitabilities` argument

- \\E\\:

  `E` argument, scaling factor for the stock that is to be caught, per
  month

- \\\Delta t\\:

  Length of current step as a proportion of the year, e.g. 0.25. See
  `cur_step_size` in
  [`g3a_time`](https://gadget-framework.github.io/gadget3/dev/reference/action_time.md)

- \\N\_{pl}\\:

  Number of prey in length cell for prey \\p\\, length \\l\\

- \\W\_{pl}\\:

  Mean weight of prey in length cell for prey \\p\\, length \\l\\

### g3a_predate_catchability_project

The formula used depends on the `unit` parameter. "biomass", "effort",
"individuals" are equivalent to totalfleet / linearfleet & numberfleet
respectively. However, \\E\\ will switch from landings to quota once the
model is projecting.

### g3a_predate_catchability_effortfleet

This is a multi-species extension to linearfleet, allowing
differently-parameterized catchability per-stock: \$\$ F\_{pl} = S
N\_{pl} W\_{pl} \$\$ \$\$ C\_{pl} = c\_{s} E \Delta t F\_{pl} \$\$

- \\S\\:

  Suitability form `suitabilities` argument

- \\c\_{s}\\:

  `catchability_fs` argument for the current stock

- \\E\\:

  `E` argument, scaling factor for the stock that is to be caught, per
  month

- \\\Delta t\\:

  Length of current step as a proportion of the year, e.g. 0.25. See
  `cur_step_size` in
  [`g3a_time`](https://gadget-framework.github.io/gadget3/dev/reference/action_time.md)

- \\N\_{pl}\\:

  Number of prey in length cell for prey \\p\\, length \\l\\

- \\W\_{pl}\\:

  Mean weight of prey in length cell for prey \\p\\, length \\l\\

### g3a_predate_catchability_quotafleet

A [formula](https://rdrr.io/r/stats/formula.html) onject that defines
catch based on the available biomass of the stock multiplied by a
scaling factor set according to a simple harvest control rule: \$\$
F\_{pl} = S N\_{pl} W\_{pl} \$\$ \$\$ C\_{pl} = q E \Delta t F\_{pl}
\$\$

- \\q\\:

  quota selected from `quota_table`, corresponding to the total biomass
  of `sum_stocks`. For example, given
  `data.frame(biomass = c(10000, Inf), quota = I(list(g3_parameterized('quota.low'), g3_parameterized('quota.high'))))`,
  'quota.low' will be chosen when total biomass is less than 10000,
  otherwise 'quota.high' will be used.

- \\S\\:

  Suitability form `suitabilities` argument

- \\E\\:

  `E` argument, scaling factor for the stock that is to be caught, per
  month

- \\\Delta t\\:

  Length of current step as a proportion of the year, e.g. 0.25. See
  `cur_step_size` in
  [`g3a_time`](https://gadget-framework.github.io/gadget3/dev/reference/action_time.md)

- \\N\_{pl}\\:

  Number of prey in length cell for prey \\p\\, length \\l\\

- \\W\_{pl}\\:

  Mean weight of prey in length cell for prey \\p\\, length \\l\\

...if `recalc_f` is set, this will only be recaculated when true. Any
other step will use the previous value.

### g3a_predate_maxconsumption

[formula](https://rdrr.io/r/stats/formula.html) objects that define a
predator's maximum consumption: \$\$ M\_{L} = m_0 \Delta t
e^{(m_1T-m_2T^3)} L^{m_3} \$\$

- \\m_x\\:

  `mx` parameter, for \\M_L\\, maximum possible consumption for the
  predator on the current timestep

- \\\Delta t\\:

  Length of current step as a proportion of the year, e.g. 0.25. See
  `cur_step_size` in
  [`g3a_time`](https://gadget-framework.github.io/gadget3/dev/reference/action_time.md)

- \\T\\:

  `temperature` parameter, formula representing current temperature

### g3a_predate_catchability_predator

[formula](https://rdrr.io/r/stats/formula.html) objects that define the
predator/prey relationship: \$\$ F\_{pl} = (S E\_{p} N\_{pl}
W\_{pl})^{d_p} \$\$ \$\$ C\_{pl} = \frac{ N\_{L} M\_{L} \psi_L F\_{pl}
}{ E\_{p} \displaystyle \sum\_{\it preys}^p \sum\_{\it lengths}^l
F\_{pl} } \$\$ \$\$ \psi\_{L} = \frac{ \displaystyle \sum\_{\it preys}^p
\sum\_{\it lengths}^l F\_{pl} }{ H \Delta t + \displaystyle \sum\_{\it
preys}^p \sum\_{\it lengths}^l F\_{pl} } \$\$

- \\S\\:

  Suitability form `suitabilities` argument

- \\\Delta t\\:

  Length of current step as a proportion of the year, e.g. 0.25. See
  `cur_step_size` in
  [`g3a_time`](https://gadget-framework.github.io/gadget3/dev/reference/action_time.md)

- \\N\_{pl}\\:

  Number of prey in length cell for prey \\p\\, length \\l\\

- \\W\_{pl}\\:

  Mean weight of prey in length cell for prey \\p\\, length \\l\\

- \\M_L\\:

  Maximum possible consumption for the predator on the current timestep,
  in in kilojoules per month. See `g3a_predate_maxconsumption`

- \\L\\:

  Length of the current predator

- \\E_p\\:

  `energycontent` parameter, the energy content of prey

- \\H\\:

  `half_feeding_f` parameter, the biomass of prey required to allow the
  predator to consume prey at half the maximum consumption level

- \\T\\:

  `temperature` parameter, formula representing current temperature

### g3a_predate

An action (i.e. list of formula objects) that will...

1.  For each prey, collect all suitable stock into a
    `predstock_prey_stock__suit` variable, using the `catchability_f`
    \\F_pl\\ formula. The units here will depend on the `catchability_f`
    method used.

2.  After all predator consumption is done, scale consumption using the
    `catchability_f` \\C_pl\\ formula into `predstock_prey_stock__cons`,
    summed into `prey_stock__totalpredate`

3.  Calculate `prey_stock__consratio` (ratio of consumed to available),
    capping using `overconsumption_f`. Update `prey_stock__num`

4.  Recalculate `predstock_prey_stock__cons`,
    `predstock_prey_stock__suit`, post-overconsumption

## See also

<https://gadget-framework.github.io/gadget2/userguide/chap-stock.html#sec:stockpredator>,
[`g3_stock`](https://gadget-framework.github.io/gadget3/dev/reference/stock.md)

## Examples

``` r
areas <- c(a = 1, b = 2)
ling_imm <- g3_stock(c(species = 'ling', 'imm'), seq(20, 156, 4)) %>% g3s_age(3, 10)
ling_mat <- g3_stock(c(species = 'ling', 'mat'), seq(20, 156, 4)) %>% g3s_age(5, 15)
lln <- g3_fleet('lln') %>% g3s_livesonareas(areas[c('a', 'b')])

# Invent a lln_landings table
lln_landings <- expand.grid(
    year = 1999:2000,
    step = c(1, 2),
    area = areas[c('a', 'b')])
lln_landings$total_weight <- floor(runif(nrow(lln_landings), min=100, max=999))

# g3a_predate_catchability_totalfleet(): Set catch accordings to landings data
predate_action <- g3a_predate_fleet(
    lln,
    list(ling_imm, ling_mat),
    suitabilities = g3_suitability_exponentiall50(by_stock = 'species'),
    catchability_f = g3a_predate_catchability_totalfleet(
        g3_timeareadata('lln_landings', lln_landings, "total_weight") ))

# g3a_predate_catchability_numberfleet(): Fixed quota of 1000 fish
predate_action <- g3a_predate_fleet(
    lln,
    list(ling_imm, ling_mat),
    suitabilities = g3_suitability_exponentiall50(by_stock = 'species'),
    catchability_f = g3a_predate_catchability_numberfleet(
        g3_parameterized(
            'quota',
            value = 1000,
            by_predator = TRUE,
            scale = 0.5,
            optimise = FALSE) ))
attr(suppressWarnings(g3_to_r(list(predate_action))), 'parameter_template')
#> $ling.lln.alpha
#> [1] 0
#> 
#> $ling.lln.l50
#> [1] 0
#> 
#> $lln.quota
#> [1] 1000
#> 
```
