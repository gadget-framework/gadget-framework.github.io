# Package index

## G3 stock functions

Create stock objects, or add additional dimensions to a stock object

- [`g3_stock()`](https://gadget-framework.github.io/gadget3/dev/reference/stock.md)
  [`g3_stock_instance()`](https://gadget-framework.github.io/gadget3/dev/reference/stock.md)
  [`g3_fleet()`](https://gadget-framework.github.io/gadget3/dev/reference/stock.md)
  [`g3_stock_def()`](https://gadget-framework.github.io/gadget3/dev/reference/stock.md)
  [`g3s_clone()`](https://gadget-framework.github.io/gadget3/dev/reference/stock.md)
  [`g3_is_stock()`](https://gadget-framework.github.io/gadget3/dev/reference/stock.md)
  : Gadget3 stock storage
- [`g3s_age()`](https://gadget-framework.github.io/gadget3/dev/reference/stock_age.md)
  [`g3s_agegroup()`](https://gadget-framework.github.io/gadget3/dev/reference/stock_age.md)
  : Gadget3 stock age dimensions
- [`g3_areas()`](https://gadget-framework.github.io/gadget3/dev/reference/stock_areas.md)
  [`g3s_livesonareas()`](https://gadget-framework.github.io/gadget3/dev/reference/stock_areas.md)
  [`g3s_areagroup()`](https://gadget-framework.github.io/gadget3/dev/reference/stock_areas.md)
  : Gadget3 stock area dimensions
- [`g3s_tag()`](https://gadget-framework.github.io/gadget3/dev/reference/stock_tag.md)
  : Gadget3 tag dimension
- [`g3s_time_convert()`](https://gadget-framework.github.io/gadget3/dev/reference/stock_time.md)
  [`g3s_time()`](https://gadget-framework.github.io/gadget3/dev/reference/stock_time.md)
  : Gadget3 stock time dimensions

## G3 action functions

Actions add functionalty into a model, operating on stock objects

- [`g3_action_order`](https://gadget-framework.github.io/gadget3/dev/reference/action_order.md)
  : Standard gadget3 order of actions
- [`g3a_age()`](https://gadget-framework.github.io/gadget3/dev/reference/action_age.md)
  : Gadget3 age action
- [`g3a_grow_lengthvbsimple()`](https://gadget-framework.github.io/gadget3/dev/reference/action_grow.md)
  [`g3a_grow_weightsimple()`](https://gadget-framework.github.io/gadget3/dev/reference/action_grow.md)
  [`g3a_grow_impl_bbinom()`](https://gadget-framework.github.io/gadget3/dev/reference/action_grow.md)
  [`g3a_grow_length_multspec()`](https://gadget-framework.github.io/gadget3/dev/reference/action_grow.md)
  [`g3a_grow_weight_multspec()`](https://gadget-framework.github.io/gadget3/dev/reference/action_grow.md)
  [`g3a_grow_length_weightjones()`](https://gadget-framework.github.io/gadget3/dev/reference/action_grow.md)
  [`g3a_grow_weight_weightjones()`](https://gadget-framework.github.io/gadget3/dev/reference/action_grow.md)
  [`g3a_growmature()`](https://gadget-framework.github.io/gadget3/dev/reference/action_grow.md)
  : Gadget3 growth action
- [`g3a_mature_continuous()`](https://gadget-framework.github.io/gadget3/dev/reference/action_mature.md)
  [`g3a_mature_constant()`](https://gadget-framework.github.io/gadget3/dev/reference/action_mature.md)
  [`g3a_mature()`](https://gadget-framework.github.io/gadget3/dev/reference/action_mature.md)
  : Gadget3 maturity action
- [`g3a_migrate_normalize()`](https://gadget-framework.github.io/gadget3/dev/reference/action_migrate.md)
  [`g3a_migrate()`](https://gadget-framework.github.io/gadget3/dev/reference/action_migrate.md)
  : Gadget3 migration action
- [`g3a_naturalmortality_exp()`](https://gadget-framework.github.io/gadget3/dev/reference/action_naturalmortality.md)
  [`g3a_naturalmortality()`](https://gadget-framework.github.io/gadget3/dev/reference/action_naturalmortality.md)
  : Gadget3 natural mortality action
- [`g3a_predate_catchability_totalfleet()`](https://gadget-framework.github.io/gadget3/dev/reference/action_predate.md)
  [`g3a_predate_catchability_numberfleet()`](https://gadget-framework.github.io/gadget3/dev/reference/action_predate.md)
  [`g3a_predate_catchability_linearfleet()`](https://gadget-framework.github.io/gadget3/dev/reference/action_predate.md)
  [`g3a_predate_catchability_project()`](https://gadget-framework.github.io/gadget3/dev/reference/action_predate.md)
  [`g3a_predate_catchability_effortfleet()`](https://gadget-framework.github.io/gadget3/dev/reference/action_predate.md)
  [`g3a_predate_catchability_quotafleet()`](https://gadget-framework.github.io/gadget3/dev/reference/action_predate.md)
  [`g3a_predate_maxconsumption()`](https://gadget-framework.github.io/gadget3/dev/reference/action_predate.md)
  [`g3a_predate_catchability_predator()`](https://gadget-framework.github.io/gadget3/dev/reference/action_predate.md)
  [`g3a_predate()`](https://gadget-framework.github.io/gadget3/dev/reference/action_predate.md)
  [`g3a_predate_fleet()`](https://gadget-framework.github.io/gadget3/dev/reference/action_predate.md)
  [`g3a_predate_totalfleet()`](https://gadget-framework.github.io/gadget3/dev/reference/action_predate.md)
  : Gadget3 predation actions
- [`g3a_renewal_vonb_recl()`](https://gadget-framework.github.io/gadget3/dev/reference/action_renewal.md)
  [`g3a_renewal_vonb_t0()`](https://gadget-framework.github.io/gadget3/dev/reference/action_renewal.md)
  [`g3a_renewal_initabund()`](https://gadget-framework.github.io/gadget3/dev/reference/action_renewal.md)
  [`g3a_initialconditions_normalparam()`](https://gadget-framework.github.io/gadget3/dev/reference/action_renewal.md)
  [`g3a_initialconditions_normalcv()`](https://gadget-framework.github.io/gadget3/dev/reference/action_renewal.md)
  [`g3a_renewal_normalparam()`](https://gadget-framework.github.io/gadget3/dev/reference/action_renewal.md)
  [`g3a_renewal_normalcv()`](https://gadget-framework.github.io/gadget3/dev/reference/action_renewal.md)
  [`g3a_otherfood()`](https://gadget-framework.github.io/gadget3/dev/reference/action_renewal.md)
  [`g3a_otherfood_normalparam()`](https://gadget-framework.github.io/gadget3/dev/reference/action_renewal.md)
  [`g3a_otherfood_normalcv()`](https://gadget-framework.github.io/gadget3/dev/reference/action_renewal.md)
  : Gadget3 renewal actions
- [`g3a_report_stock()`](https://gadget-framework.github.io/gadget3/dev/reference/action_report.md)
  [`g3a_report_history()`](https://gadget-framework.github.io/gadget3/dev/reference/action_report.md)
  [`g3a_report_detail()`](https://gadget-framework.github.io/gadget3/dev/reference/action_report.md)
  : Gadget3 report actions
- [`g3a_spawn_recruitment_fecundity()`](https://gadget-framework.github.io/gadget3/dev/reference/action_spawn.md)
  [`g3a_spawn_recruitment_simplessb()`](https://gadget-framework.github.io/gadget3/dev/reference/action_spawn.md)
  [`g3a_spawn_recruitment_ricker()`](https://gadget-framework.github.io/gadget3/dev/reference/action_spawn.md)
  [`g3a_spawn_recruitment_bevertonholt()`](https://gadget-framework.github.io/gadget3/dev/reference/action_spawn.md)
  [`g3a_spawn_recruitment_bevertonholt_ss3()`](https://gadget-framework.github.io/gadget3/dev/reference/action_spawn.md)
  [`g3a_spawn_recruitment_hockeystick()`](https://gadget-framework.github.io/gadget3/dev/reference/action_spawn.md)
  [`g3a_spawn()`](https://gadget-framework.github.io/gadget3/dev/reference/action_spawn.md)
  : Gadget3 spawning action
- [`g3a_spmodel_logistic()`](https://gadget-framework.github.io/gadget3/dev/reference/action_spmodel.md)
  [`g3a_spmodel()`](https://gadget-framework.github.io/gadget3/dev/reference/action_spmodel.md)
  : Gadget3 surplus production model
- [`g3a_predate_tagrelease()`](https://gadget-framework.github.io/gadget3/dev/reference/action_tagging.md)
  [`g3a_tag_shedding()`](https://gadget-framework.github.io/gadget3/dev/reference/action_tagging.md)
  : Gadget3 tag-release action
- [`g3a_time()`](https://gadget-framework.github.io/gadget3/dev/reference/action_time.md)
  : Gadget3 timekeeping actions
- [`g3a_weightloss()`](https://gadget-framework.github.io/gadget3/dev/reference/action_weightloss.md)
  : Gadget3 weightloss action
- [`g3l_bounds_penalty()`](https://gadget-framework.github.io/gadget3/dev/reference/likelihood_bounds.md)
  : Gadget3 likelihood bounds_penalty action
- [`g3l_ckmr_po()`](https://gadget-framework.github.io/gadget3/dev/reference/likelihood_ckmr_po.md)
  : Gadget3 CKMR likelihood
- [`g3l_distribution_sumofsquares()`](https://gadget-framework.github.io/gadget3/dev/reference/likelihood_distribution.md)
  [`g3l_distribution_multinomial()`](https://gadget-framework.github.io/gadget3/dev/reference/likelihood_distribution.md)
  [`g3l_distribution_multivariate()`](https://gadget-framework.github.io/gadget3/dev/reference/likelihood_distribution.md)
  [`g3l_distribution_surveyindices_log()`](https://gadget-framework.github.io/gadget3/dev/reference/likelihood_distribution.md)
  [`g3l_distribution_surveyindices_linear()`](https://gadget-framework.github.io/gadget3/dev/reference/likelihood_distribution.md)
  [`g3l_distribution_sumofsquaredlogratios()`](https://gadget-framework.github.io/gadget3/dev/reference/likelihood_distribution.md)
  [`g3l_abundancedistribution()`](https://gadget-framework.github.io/gadget3/dev/reference/likelihood_distribution.md)
  [`g3l_catchdistribution()`](https://gadget-framework.github.io/gadget3/dev/reference/likelihood_distribution.md)
  [`g3_distribution_preview()`](https://gadget-framework.github.io/gadget3/dev/reference/likelihood_distribution.md)
  : Gadget3 likelihood actions
- [`g3l_random_dnorm()`](https://gadget-framework.github.io/gadget3/dev/reference/likelihood_random.md)
  [`g3l_random_walk()`](https://gadget-framework.github.io/gadget3/dev/reference/likelihood_random.md)
  : Gadget3 random effects likelihood actions
- [`g3l_sparsesample_linreg()`](https://gadget-framework.github.io/gadget3/dev/reference/likelihood_sparsesample.md)
  [`g3l_sparsesample_sumsquares()`](https://gadget-framework.github.io/gadget3/dev/reference/likelihood_sparsesample.md)
  [`g3l_sparsesample()`](https://gadget-framework.github.io/gadget3/dev/reference/likelihood_sparsesample.md)
  : Gadget3 likelihood actions for sparse data
- [`g3l_understocking()`](https://gadget-framework.github.io/gadget3/dev/reference/likelihood_understocking.md)
  : Gadget3 likelihood understocking action

## G3 projections

Additions to your model to allow projections

- [`g3_param_project_dlnorm()`](https://gadget-framework.github.io/gadget3/dev/reference/param_project.md)
  [`g3_param_project_dnorm()`](https://gadget-framework.github.io/gadget3/dev/reference/param_project.md)
  [`g3_param_project_rwalk()`](https://gadget-framework.github.io/gadget3/dev/reference/param_project.md)
  [`g3_param_project_ar1()`](https://gadget-framework.github.io/gadget3/dev/reference/param_project.md)
  [`g3_param_project_logar1()`](https://gadget-framework.github.io/gadget3/dev/reference/param_project.md)
  [`g3_param_project_bootstrap()`](https://gadget-framework.github.io/gadget3/dev/reference/param_project.md)
  [`g3_param_project()`](https://gadget-framework.github.io/gadget3/dev/reference/param_project.md)
  : Gadget3 projected parameters
- [`g3_quota_hockeystick()`](https://gadget-framework.github.io/gadget3/dev/reference/quota.md)
  [`g3_quota_hockeyfleet()`](https://gadget-framework.github.io/gadget3/dev/reference/quota.md)
  [`g3_quota_assess()`](https://gadget-framework.github.io/gadget3/dev/reference/quota.md)
  [`g3_quota()`](https://gadget-framework.github.io/gadget3/dev/reference/quota.md)
  : Gadget3 projected quotas

## G3 utilities

Tools to aid customising G3 actions, applicable to many actions

- [`g3a_trace_var()`](https://gadget-framework.github.io/gadget3/dev/reference/action_trace.md)
  [`g3a_trace_timings()`](https://gadget-framework.github.io/gadget3/dev/reference/action_trace.md)
  : Tracing and debugging tools
- [`g3_array_agg()`](https://gadget-framework.github.io/gadget3/dev/reference/array_utils.md)
  [`g3_array_combine()`](https://gadget-framework.github.io/gadget3/dev/reference/array_utils.md)
  [`g3_array_plot()`](https://gadget-framework.github.io/gadget3/dev/reference/array_utils.md)
  : Gadget3 array-handling utilities
- [`g3_formula()`](https://gadget-framework.github.io/gadget3/dev/reference/formula_utils.md)
  : Gadget3 formula helpers
- [`g3_parameterized()`](https://gadget-framework.github.io/gadget3/dev/reference/params.md)
  : Gadget3 parameter helpers
- [`g3_suitability_exponentiall50()`](https://gadget-framework.github.io/gadget3/dev/reference/suitability.md)
  [`g3_suitability_andersen()`](https://gadget-framework.github.io/gadget3/dev/reference/suitability.md)
  [`g3_suitability_andersenfleet()`](https://gadget-framework.github.io/gadget3/dev/reference/suitability.md)
  [`g3_suitability_gamma()`](https://gadget-framework.github.io/gadget3/dev/reference/suitability.md)
  [`g3_suitability_exponential()`](https://gadget-framework.github.io/gadget3/dev/reference/suitability.md)
  [`g3_suitability_straightline()`](https://gadget-framework.github.io/gadget3/dev/reference/suitability.md)
  [`g3_suitability_constant()`](https://gadget-framework.github.io/gadget3/dev/reference/suitability.md)
  [`g3_suitability_richards()`](https://gadget-framework.github.io/gadget3/dev/reference/suitability.md)
  : Gadget3 suitability formulae
- [`g3_timeareadata()`](https://gadget-framework.github.io/gadget3/dev/reference/timedata.md)
  : Gadget3 time-based data
- [`g3_timevariable()`](https://gadget-framework.github.io/gadget3/dev/reference/timevariable.md)
  : Gadget3 time-based formulas

## G3 compilation

Functions converting actions into code, or other formats

- [`g3_eval()`](https://gadget-framework.github.io/gadget3/dev/reference/eval.md)
  : Evaluate G3 forumulas
- [`g3_init_val()`](https://gadget-framework.github.io/gadget3/dev/reference/init_val.md)
  : Gadget3 parameter value setter
- [`g3_to_desc()`](https://gadget-framework.github.io/gadget3/dev/reference/run_desc.md)
  : Gadget3 actions into R code
- [`g3_to_r()`](https://gadget-framework.github.io/gadget3/dev/reference/run_r.md)
  [`print(`*`<g3_r>`*`)`](https://gadget-framework.github.io/gadget3/dev/reference/run_r.md)
  : Gadget3 actions into R code
- [`g3_to_tmb()`](https://gadget-framework.github.io/gadget3/dev/reference/run_tmb.md)
  [`g3_tmb_adfun()`](https://gadget-framework.github.io/gadget3/dev/reference/run_tmb.md)
  [`g3_tmb_fn()`](https://gadget-framework.github.io/gadget3/dev/reference/run_tmb.md)
  [`g3_tmb_par()`](https://gadget-framework.github.io/gadget3/dev/reference/run_tmb.md)
  [`g3_tmb_lower()`](https://gadget-framework.github.io/gadget3/dev/reference/run_tmb.md)
  [`g3_tmb_upper()`](https://gadget-framework.github.io/gadget3/dev/reference/run_tmb.md)
  [`g3_tmb_parscale()`](https://gadget-framework.github.io/gadget3/dev/reference/run_tmb.md)
  [`g3_tmb_relist()`](https://gadget-framework.github.io/gadget3/dev/reference/run_tmb.md)
  : Gadget3 actions into TMB code

## G3 internals

Tools useful when writing your own G3 actions

- [`g3_native()`](https://gadget-framework.github.io/gadget3/dev/reference/aaa_lang.md)
  [`g3_global_formula()`](https://gadget-framework.github.io/gadget3/dev/reference/aaa_lang.md)
  : Gadget3 language utilities
- [`g3_env`](https://gadget-framework.github.io/gadget3/dev/reference/aab_env.md)
  [`ADREPORT`](https://gadget-framework.github.io/gadget3/dev/reference/aab_env.md)
  [`as_integer`](https://gadget-framework.github.io/gadget3/dev/reference/aab_env.md)
  [`as.numeric`](https://gadget-framework.github.io/gadget3/dev/reference/aab_env.md)
  [`assert_msg`](https://gadget-framework.github.io/gadget3/dev/reference/aab_env.md)
  [`avoid_zero`](https://gadget-framework.github.io/gadget3/dev/reference/aab_env.md)
  [`avoid_zero_vec`](https://gadget-framework.github.io/gadget3/dev/reference/aab_env.md)
  [`bounded`](https://gadget-framework.github.io/gadget3/dev/reference/aab_env.md)
  [`bounded_vec`](https://gadget-framework.github.io/gadget3/dev/reference/aab_env.md)
  [`g3_matrix_vec`](https://gadget-framework.github.io/gadget3/dev/reference/aab_env.md)
  [`lgamma_vec`](https://gadget-framework.github.io/gadget3/dev/reference/aab_env.md)
  [`logspace_add`](https://gadget-framework.github.io/gadget3/dev/reference/aab_env.md)
  [`normalize_vec`](https://gadget-framework.github.io/gadget3/dev/reference/aab_env.md)
  [`nvl`](https://gadget-framework.github.io/gadget3/dev/reference/aab_env.md)
  [`print_array`](https://gadget-framework.github.io/gadget3/dev/reference/aab_env.md)
  [`ratio_add_pop`](https://gadget-framework.github.io/gadget3/dev/reference/aab_env.md)
  [`REPORT`](https://gadget-framework.github.io/gadget3/dev/reference/aab_env.md)
  [`REprintf`](https://gadget-framework.github.io/gadget3/dev/reference/aab_env.md)
  [`Rprintf`](https://gadget-framework.github.io/gadget3/dev/reference/aab_env.md)
  [`nonconform_mult`](https://gadget-framework.github.io/gadget3/dev/reference/aab_env.md)
  [`nonconform_add`](https://gadget-framework.github.io/gadget3/dev/reference/aab_env.md)
  [`nonconform_div`](https://gadget-framework.github.io/gadget3/dev/reference/aab_env.md)
  [`nonconform_divavz`](https://gadget-framework.github.io/gadget3/dev/reference/aab_env.md)
  : Gadget3 global environment
- [`g3a_renewal_vonb()`](https://gadget-framework.github.io/gadget3/dev/reference/deprecated.md)
  : Deprecated gadget3 functions
- [`dif_pmax`](https://gadget-framework.github.io/gadget3/dev/reference/env_dif.md)
  [`dif_pmin`](https://gadget-framework.github.io/gadget3/dev/reference/env_dif.md)
  [`dif_pminmax`](https://gadget-framework.github.io/gadget3/dev/reference/env_dif.md)
  : g3 env: differentiable functions
- [`g3_idx`](https://gadget-framework.github.io/gadget3/dev/reference/language.md)
  [`g3_param`](https://gadget-framework.github.io/gadget3/dev/reference/language.md)
  [`g3_param_vector`](https://gadget-framework.github.io/gadget3/dev/reference/language.md)
  [`g3_param_table`](https://gadget-framework.github.io/gadget3/dev/reference/language.md)
  [`g3_with`](https://gadget-framework.github.io/gadget3/dev/reference/language.md)
  : G3 language extensions to R
- [`g3_step()`](https://gadget-framework.github.io/gadget3/dev/reference/step.md)
  : G3 stock\_\* transformation functions
