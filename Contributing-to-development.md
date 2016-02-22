If you are interested in contributing to development feel free to submit a pull request and/or contact us to discuss. If you plan to contribute an entirely new modeling function please see the list below for some rough guidelines and the [Adding a new model to rstanarm](https://github.com/stan-dev/rstanarm/wiki/Adding-a-new-model-to-rstanarm) page for a step-by-step demonstration of the full process.


### Guidelines for contributing a new modeling function:

  1. The stan\_* (e.g. `stan_glm`) wrapper function should take (almost) all of the same arguments as the function it emulates (e.g. `glm`) but unnecessary arguments can be dropped. The likelihood of the data must be the same in both cases.
  2. The `...` is always passed to the underlying **rstan** estimation function (e.g. `sampling`) so that the user can specify the number of chains, etc. Put the `...` in the argument list after the arguments from the emulated function but before any **rstanarm**-specific arguments like `priors` (unless the `...` comes earlier in the emulated function's argument list as in `polr`).
  3. After that, you can add additional arguments that often pertain to the priors used by Stan.
  4. The .stan files go in the `exec/` subdirectory; try to make them as abstract, numerically stable, fast, etc. as possible (at the expense of readability if necessary).
  5. The `R/stanmodels.R` file just creates a bunch of `stanmodel` objects that are passed to the **rstan** estimation functions (`sampling`, `optimizing`, or `vb`).
  6. The order of the returned parameters should be intercept(s) (if any), regression coefficients, nuisance parameters, generated quantities, anything else. Use the `pars` argument to the **rstan** estimation functions if necessary to achieve this ordering.
  7. Do not store any quantities whose number is proportional to the sample size. If necessary, generate such things inside R so that we can aggregate over them incrementally (e.g. importance sampling weighted LOO-CV).
  8. Do generate the (typically scalar, unless outcome is multivariate) sample average posterior predictive distribution of the outcome and call it `mean_PPD`. This is useful for checking.
  9. Utilize user-defined Stan functions wherever possible. Verify they are correct in `tests/testthat/test_stan_functions.R`. These tests should mostly utilize `algorithm="optimizing"` and `NULL` priors so that the results are within numerical tolerance of the function being emulated.