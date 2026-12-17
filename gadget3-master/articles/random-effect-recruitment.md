# Random effects & projections

Random effects in TMB run an inner optimisation problem for each run of
the model being optimised. To include random effects in a gadget3 model,
you use the
[`g3_param_project()`](https://gadget-framework.github.io/gadget3/dev/reference/param_project.md)
series of functions.

[`g3_param_project()`](https://gadget-framework.github.io/gadget3/dev/reference/param_project.md)
works very much like `g3_parameterized(by_year = TRUE)`, introducing a
time-vector of parameters into a model. However, it also adds a
likelihood component describing a relationship between each element of
the time-vector, which is then used to pick values for projections.

For instance using `g3_param_project("M", g3_param_project_dnorm())` as
the definition of “M” in
[`g3a_naturalmortality()`](https://gadget-framework.github.io/gadget3/dev/reference/action_naturalmortality.md)
will result in the following parameters:

``` r

st <- g3_stock(c(species = "fish", "imm"), 1:10 * 10)
actions <- list(
    g3a_time(2000, 2003, c(6,6)),
    g3a_naturalmortality(st, g3a_naturalmortality_exp(
        g3_param_project("M", g3_param_project_dnorm()) )))
model_cpp <- g3_to_tmb(actions)
attr(model_cpp, "parameter_template")[,c("switch", "random", "source")]
```

    ##                                  switch random                 source
    ## retro_years                 retro_years  FALSE               g3a_time
    ## proj_dnorm_M_weight proj_dnorm_M_weight  FALSE       g3_param_project
    ## M.proj.dnorm.mean     M.proj.dnorm.mean  FALSE g3_param_project_dnorm
    ## M.proj.dnorm.stddev M.proj.dnorm.stddev  FALSE g3_param_project_dnorm
    ## M.2000.1                       M.2000.1   TRUE       g3_param_project
    ## M.2001.1                       M.2001.1   TRUE       g3_param_project
    ## M.2002.1                       M.2002.1   TRUE       g3_param_project
    ## M.2003.1                       M.2003.1   TRUE       g3_param_project
    ## M.2000.2                       M.2000.2   TRUE       g3_param_project
    ## M.2001.2                       M.2001.2   TRUE       g3_param_project
    ## M.2002.2                       M.2002.2   TRUE       g3_param_project
    ## M.2003.2                       M.2003.2   TRUE       g3_param_project
    ## project_years             project_years  FALSE               g3a_time

- `M.(year).(step)`: The time-vector of M values to use in historical
  timesteps
- `M.proj.dnorm.mean` / `M.proj.dnorm.stddev`: The parameters of the
  normal distribution we expect `M` to meet. These will…
  - Add the time-vector’s deviance from the ideal distribution to the
    model likelihood, so optimised solutions should fit the
    distribution.
  - Be used to select future values of `M` when projecting
- `proj_dnorm_M_weight`: The weighting of the likelihood component used
  above

## Defining recruitment as a random effect

For a more complete example, we create a single-stock model, with a
g3l_abundancedistribution() likelihood component enforcing constant
abundance. We define the renewal rate using
[`g3_param_project()`](https://gadget-framework.github.io/gadget3/dev/reference/param_project.md)
with
[`g3_param_project_logar1()`](https://gadget-framework.github.io/gadget3/dev/reference/param_project.md):

``` r

stocks <- list(
    imm = g3_stock(c(species = "fish", "imm"), 1:10 * 10) |> g3s_age(1, 5) )

## Generate some abundnace data for ages 4 & 5, the stock should be stable, however the data is noisy
old.seed <- mget(c(".Random.seed"), envir = globalenv(), ifnotfound = list(NULL))[[1]]
set.seed(42)
dist_age4 <- expand.grid(year = 2000:2030, step = 1, age = 4, number = NA)
dist_age4$number <- rnorm(nrow(dist_age4), 1.75e7, 2e6)
dist_age5 <- expand.grid(year = 2000:2030, step = 1, age = 5, number = NA)
dist_age5$number <- rnorm(nrow(dist_age5), 3.75e7, 2e6)
set.seed(old.seed)

## Single stock model, using our generated data as an abundance index
actions <- list(
    g3a_time(2000, 2030, step_lengths = c(6,6)),
    g3a_age(stocks$imm),
    g3a_initialconditions_normalcv(stocks$imm, factor_f = g3a_renewal_initabund(
        # Single initial abundance, age structure then comes from M & init.F, rather than a free parameter per age
        init = g3_parameterized("init", by_stock = TRUE),
        # Single M, not per-age. Not enough data to inform the model otherwise
        M = g3_parameterized("M", by_stock = TRUE),
        # Age 1 is recruited in the first year, so would be confounded with renewal
        proportion_f = ~if (age < 2) 0 else 1 )),
    g3a_naturalmortality(stocks$imm, g3a_naturalmortality_exp(
        g3_parameterized("M", by_stock = TRUE) )),
    g3a_growmature(stocks$imm, g3a_grow_impl_bbinom(maxlengthgroupgrowth = 4L)),
    g3a_renewal_normalparam(
      stocks$imm,
      factor_f = g3_param_project(
        "rec",
        g3_param_project_logar1(),
        scale = "scalar",
        by_stock = stocks,
        by_step = FALSE ),
      run_step = 1 ),

    g3l_abundancedistribution(
        "dist_older",
        rbind(dist_age4, dist_age5),
        stocks = stocks,
        # NB: Fix alpha/beta, abundance should match given values absolutely
        function_f = g3l_distribution_surveyindices_log(alpha = 0, beta = 1),
        report = TRUE,
        nll_breakdown = TRUE),
    NULL )

full_actions <- c(actions, list(
    g3a_report_detail(actions),
    g3a_report_history(actions, "__num$|__wgt$", out_prefix="dend_"),  # NB: Late reporting
    g3l_bounds_penalty(actions),
    NULL ))
model_cpp <- g3_to_tmb(full_actions)
```

Next, we define some initial parameters to use.

Note in particular that we are optimising the parameters for the
distribution governing the time-vector. The aim here is roughly that the
outer optimisation will decide on values here that meet the overall
model, the inner optimistation will choose values that meet the
distribution.

``` r

## Define baseline parameters / fixed-effects
attr(model_cpp, "parameter_template") |>
  g3_init_val("*.init.scalar", 10, optimise = FALSE) |>
  g3_init_val("*.init", 1e4, lower = 1e1, upper = 1e8) |>
  g3_init_val("*.M", 0.5, lower = 0.1, upper = 1) |>
  # NB: Fix init.F, otherwise the optimiser would trade it off against M
  g3_init_val("init.F", 0.1, optimise = FALSE) |>
  g3_init_val("*_imm.Linf", 144.645) |>
  g3_init_val("*.K", 0.3, lower = 0.04, upper = 1.2) |>
  # NB: We don't optimise here since the model defines no length/weight structure, only counts
  g3_init_val("*.t0", -0.8, optimise = FALSE) |>
  g3_init_val("*.walpha", 0.01, optimise = FALSE) |>
  g3_init_val("*.wbeta", 3, optimise = FALSE) |>
  g3_init_val("*.rec.scalar", 10, optimise = FALSE) |>
  g3_init_val("fish_imm.rec.proj.logar1.level", value = 5e2, lower = 1e1, upper = 5e5) |>
  g3_init_val("fish_imm.rec.proj.logar1.stddev", value = 0.1, lower = 1e-15, upper = 1e4) |>
  # NB: Relative weight is important, but g3_iterative isn't handling this for you yet
  g3_init_val("proj_logar1_fish_imm_weight.proj_logar1_rec_weight", 1e0) |>
  identity() -> params.in
```

To give something to compare against, optimise first with recruitment as
a fixed-effect, which should still work, as the score for fixed & random
effects is combined:

``` r

params.in |>
  # NB: level = init value, to be internally consistent
  g3_init_val("*.rec.#", value = 5e2, lower = 1e1, upper = 1e6, random = FALSE) |>
  identity() -> params.fixed
obj.fix <- g3_tmb_adfun(model_cpp, params.fixed, silent = TRUE)
```

    ## using C++ compiler: 'g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0'

``` r

params.fixout <- gadgetutils::g3_optim(obj.fix, params.fixed, control = list(maxit = 2000, trace = 0))
stopifnot(attr(params.fixout, "summary")$convergence)
```

Next, optimise the same model but using random effects for recruitment:

``` r

params.in |>
    # NB: By setting random = TRUE, any previous bounds will be cleared
    g3_init_val("*.rec.#", value = 5e2, random = TRUE) |>
    identity() -> params.rnd
obj.rnd <- g3_tmb_adfun(model_cpp, params.rnd, inner.control = list(trace = 0, maxit = 1000, tol = 1e-3), silent = TRUE)
params.rndout <- gadgetutils::g3_optim(obj.rnd, params.rnd, trace = 0)
```

    ## initial  value 20.060501 
    ## iter  10 value 2.572420
    ## final  value 2.570809 
    ## converged

``` r

stopifnot(attr(params.rndout, "summary")$convergence)
```

Both models have ended up with similar solutions:

``` r

print(cbind(params.fixout$value, params.rndout$value))
```

    ##                                                    [,1]         [,2]       
    ## retro_years                                        0            0          
    ## fish_imm.Linf                                      144.645      144.645    
    ## fish_imm.K                                         0.3          0.3        
    ## fish_imm.t0                                        -0.8         -0.8       
    ## fish_imm.lencv                                     0.1          0.1        
    ## fish_imm.init.scalar                               10           10         
    ## fish_imm.init                                      1929.936     1929.033   
    ## fish_imm.M                                         0.3804249    0.3800965  
    ## init.F                                             0.1          0.1        
    ## recage                                             0            0          
    ## fish_imm.walpha                                    0.01         0.01       
    ## fish_imm.wbeta                                     3            3          
    ## proj_logar1_fish_imm_weight.proj_logar1_rec_weight 1            1          
    ## fish_imm.rec.proj.logar1.phi                       0.8          0.8        
    ## fish_imm.rec.proj.logar1.stddev                    8.883984e-10 0.008797147
    ## fish_imm.rec.proj.logar1.level                     548.8753     537.5505   
    ## fish_imm.rec.2000                                  494.3733     549.9714   
    ## fish_imm.rec.2001                                  504.8225     547.4491   
    ## fish_imm.rec.2002                                  513.3407     545.4456   
    ## fish_imm.rec.2003                                  520.2586     543.8599   
    ## fish_imm.rec.2004                                  525.86       542.59     
    ## fish_imm.rec.2005                                  530.3846     541.5829   
    ## fish_imm.rec.2006                                  534.0322     540.7632   
    ## fish_imm.rec.2007                                  536.9683     540.1118   
    ## fish_imm.rec.2008                                  539.3289     539.5793   
    ## fish_imm.rec.2009                                  541.2248     539.1308   
    ## fish_imm.rec.2010                                  542.7463     538.7848   
    ## fish_imm.rec.2011                                  543.9666     538.5062   
    ## fish_imm.rec.2012                                  544.9448     538.2796   
    ## fish_imm.rec.2013                                  545.7287     538.0823   
    ## fish_imm.rec.2014                                  546.3565     537.9173   
    ## fish_imm.rec.2015                                  546.8594     537.809    
    ## fish_imm.rec.2016                                  547.262      537.7491   
    ## fish_imm.rec.2017                                  547.5842     537.6862   
    ## fish_imm.rec.2018                                  547.8422     537.6329   
    ## fish_imm.rec.2019                                  548.0487     537.6089   
    ## fish_imm.rec.2020                                  548.2139     537.5925   
    ## fish_imm.rec.2021                                  548.3461     537.5676   
    ## fish_imm.rec.2022                                  548.4519     537.527    
    ## fish_imm.rec.2023                                  548.5366     537.4967   
    ## fish_imm.rec.2024                                  548.6043     537.4749   
    ## fish_imm.rec.2025                                  548.6585     537.4753   
    ## fish_imm.rec.2026                                  548.7018     537.4698   
    ## fish_imm.rec.2027                                  548.7365     537.4709   
    ## fish_imm.rec.2028                                  548.7643     537.466    
    ## fish_imm.rec.2029                                  548.7865     537.4621   
    ## fish_imm.rec.2030                                  548.8042     537.459    
    ## adist_surveyindices_log_dist_older_weight          1            1          
    ## report_detail                                      1            1          
    ## fish_imm.bbin                                      0            0          
    ## fish_imm.rec.scalar                                10           10         
    ## fish_imm.rec.sd                                    10           10         
    ## project_years                                      0            0

## Projections

Given a parameterised model, projections can be performed by varying the
`project_years` parameter. Whilst you can use the objective function
above for this, it’s simpler to do so with a function designed for
single runs, produced either by `g3_tmb_fn` or `g3_tmb_r`. We will use
the latter here:

``` r

fn <- g3_tmb_fn(model_cpp)
```

The resulting `fn` function then accepts parameter tables, which we can
modify to project into the future. Our model settles at the point we
expect:

``` r

abund <- g3_array_agg(
    fn(params.rndout |> g3_init_val("project_years", 40))$dend_fish_imm__num,
    c('age', 'year'),
    age = c(4, 5),
    year = 2040:2060,
    step = 1)
print(signif(rowMeans(abund), 3))
```

    ##     age4     age5 
    ## 17100000 37100000

Plot abundance for years 4 & 5, with 40 years projection, using
level/stddev chosen by optimiser:

``` r

r <- fn(params.rndout |> g3_init_val("project_years", 40))
g3_array_plot(t(g3_array_agg(r$dend_fish_imm__num, c('age', 'year'))))
```

![](random-effect-recruitment_files/figure-html/proj-plot-all-years-1.png)

Successive calls will choose different values for the projections. Plot
20 iterations of projecting 40 years:

``` r

proj_iters <- do.call(cbind, lapply(1:20, function (i) {
    r <- fn(params.rndout |> g3_init_val("project_years", 40))

    # Generate report for age 4 abundance
    proj <- t(g3_array_agg(
        r$dend_fish_imm__num,
        c('age', 'year'),
        year = 2000:2060,
        age = 4,
        step = 1 ))
    dimnames(proj)[[2]] <- paste0("proj ", i)
    return(proj)
}))
g3_array_plot(proj_iters)
```

![](random-effect-recruitment_files/figure-html/proj-plot-20-iters-1.png)
