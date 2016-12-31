The model estimating functions are described in greater detail in their individual help pages in the **rstanarm** documentation as well as in the package vignettes. Here we provide a very brief overview:

### Regularizing linear models and analysis of variance

```{r}
stan_lm(...)
stan_aov(...)
```
Similar to `lm` or `aov` but with novel regularizing priors on the model parameters that are driven by prior beliefs about R^2, the proportion of variance in the outcome attributable to the predictors in a linear model.

### Generalized linear models

```{r}
stan_glm(...)
stan_glm.nb(...)
```

Similar to `glm` but with Gaussian, Student t, Cauchy or hierarchical shrinkage prior distributions for the coefficients and, if applicable, a half-Cauchy prior for any nuisance parameter in a Generalized Linear Model (GLM) that is characterized by a `family` object. It is also possible to estimate a negative binomial model in a similar way to the `glm.nb` function in the **MASS** package.

### Generalized linear models with group-specific terms

```{r}
stan_lmer(...)
stan_glmer(...)
stan_glmer.nb(...)
```

Similar to the `glmer`, `glmer.nb`, and `lmer` functions in the **lme4** package in that GLMs are augmented to have group-specific terms that deviate from the common coefficients according to a mean-zero multivariate normal distribution with a highly structured but unknown covariance matrix (for which **rstanarm** introduces an innovative prior distribution). MCMC provides more appropriate estimates of uncertainty for models that consist of a mix of common and group-specific parameters.

### Generalized linear additive models with group-specific terms

```{r}
stan_gamm4(...)
```

Similar to gamm4 in the **gamm4** package, which augments a GLM (possibly with group-specific terms) with nonlinear smooth functions of the predictors to form a Generalized Additive Mixed Model (GAMM). Rather than calling `glmer` like `gamm4` does, `stan_gamm4` essentially calls `stan_glmer`, which avoids the optimization issues that often crop up with GAMMs and provides better estimates for the uncertainty of the parameter estimates.

### Ordinal (and binary) regression models

```{r}
stan_polr(...)
```

Similar to `polr` in the **MASS** package in that it models an ordinal response but also implies a prior distribution on the unknown outpoints. Can also be used to model binary outcomes (Bernoulli regression), possibly while estimating an unknown exponent governing the probability of success (Scobit model).

### Beta regression models for rates (proportions) 

```{r}
stan_betareg(...)
```

Similar to `betareg` in the **betareg** package in that it models an outcome that is a rate (proportion) but, rather than performing maximum likelihood estimation, full Bayesian estimation is performed by default with customizable prior distributions for all parameters.