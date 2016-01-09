* [Student t family](#student-t-family)
* [Hierarchical shrinkage family](#hierarchical-shrinkage-family)
* [Dirichlet family](#dirichlet-family)
* [R2 family](#r2-family)
* [Covariance matrices](#covariance-matrices)

### Student t family

```{r}
normal(location = 0, scale)
student_t(df = 1, location = 0, scale)
cauchy(location = 0, scale)
```

As the degrees of freedom parameter (`df`) approaches infinity, the Student t distribution approaches the normal distribution. If the degrees of freedom are one, then the Student t distribution is the Cauchy distribution.

If scale is not specified it will default to 10 for the intercept and 2.5 for the other coefficients, unless the probit link function is used, in which case these defaults are scaled by a factor of dnorm(0)/dlogis(0), which is roughly 1.6.

*See also: the vignettes for* `stan_glm`

### Hierarchical shrinkage family

```{r}
hs(df = 3)
hs_plus(df1 = 3, df2 = 3)
```

The hierarchical shrinkage priors are normal with a mean of zero and a standard deviation that is also a random variable. The traditional hierarchical shrinkage prior utilizes a standard deviation that is distributed half Cauchy with a median of zero and a scale parameter that is also half Cauchy. This is called the "horseshoe prior". The hierarchical shrinkage (`hs`) prior in the **rstanarm** package instead utilizes a half Student t distribution for the standard deviation scaled by a half Cauchy parameter, as described by [Piironen and Vehtari (2015)](http://arxiv.org/abs/1508.02502). It is possible to change the `df` argument, the prior degrees of freedom, to obtain less or more shrinkage.

The hierarchical shrinkage plus (`hs_plus`) prior is a normal with a mean of zero and a standard deviation that is distributed as the product of two independent half Student t parameters that are each scaled by the same square root of a half Cauchy parameter. 

These hierarchical shrinkage priors have very tall modes and very fat tails. Consequently, they tend to produce posterior distributions that are very concentrated near zero, unless the predictor has a strong influence on the outcome, in which case the prior has little influence. 

*See also: [Piironen, J., and Vehtari, A. (2015). Projection predictive variable selection using Stan+R](https://arxiv.org/abs/1508.02502/)*. 


### Dirichlet family 

```{r}
dirichlet(concentration = 1)
```

The Dirichlet distribution is a multivariate generalization of the beta distribuion. It is perhaps the easiest prior distribution to specify because the concentration parameters can be interpreted as prior counts (although they need not be integers) of a multinomial random variable.

The Dirichlet distribution is used in `stan_polr` for an implicit prior on the cutpoints in an ordinal regression model. More specifically, the Dirichlet prior pertains to the prior probability of observing each category of the ordinal outcome when the predictors are at their sample means. Given these prior probabilities, it is straightforward to add them to form cumulative probabilities and then use an inverse CDF transformation of the cumulative probabilities to define the cutpoints.
If a scalar is passed to the `concentration` argument of the `dirichlet` function, then it is replicated to the appropriate length and the Dirichlet distribution is symmetric. If `concentration` is a vector and all elements are 1, then the Dirichlet distribution is jointly uniform. If all concentration parameters are equal but greater than 1 then the prior mode is that the categories are equiprobable, and the larger the value of the identical concentration parameters, the more sharply peaked the distribution is at the mode. The elements in `concentration` can also be given different values to represent that not all outcome categories are a priori equiprobable.

*See also: the vignette for* `stan_polr`

### R2 family

```{r}
R2(location, what = c("mode", "mean", "median", "log"))
```

The `stan_lm`, `stan_aov`, and `stan_polr` functions allow the user to utilize a function called `R2` to convey prior information about all the parameters. This prior hinges on prior beliefs about the location of R^2, the proportion of variance in the outcome attributable to the predictors, which has a Beta prior with first shape hyperparameter equal to half the number of predictors and second shape hyperparameter free. By specifying the prior mode (the default), mean, median, or expected log of R^2, the second shape parameter for this Beta distribution is determined internally. If `what = "log"`, `location` should be a negative scalar; otherwise it should be a scalar in the (0, 1) interval.

For example, if R^2 = 0.5, then the mode, mean, and median of the Beta distribution are all the same and thus the second shape parameter is also equal to half the number of predictors. The second shape parameter of the Beta distribution is actually the same as the shape parameter in the LKJ prior for a correlation matrix described in the previous subsection. Thus, the smaller is R^2, the larger is the shape parameter, the smaller are the prior correlations among the outcome and predictor variables, and the more concentrated near zero is the prior density for the regression coefficients. Hence, the prior on the coefficients is regularizing and should yield a posterior distribution with good out-of-sample predictions if the prior location of R2 is specified in a reasonable fashion.

*See also: the vignettes for* `stan_lm` `stan_aov` `stan_polr`

### Covariance matrices

```{r}
decov(regularization = 1, concentration = 1, shape = 1, scale = 1)
```

Covariance matrices are decomposed into correlation matrices and variances. The variances are in turn decomposed into the product of a simplex vector and the trace of the matrix. Finally, the trace is the product of the order of the matrix and the square of a scale parameter. This prior on a covariance matrix is represented by the `decov` function.

The prior for a correlation matrix is called LKJ whose density is proportional to the determinant of the correlation matrix raised to the power of a positive `regularization` parameter minus one. If `regularization = 1`, then this prior is jointly uniform over all correlation matrices of that size. If `regularization > 1`, then the identity matrix is the mode and in the unlikely case that `regularization < 1`, the identity matrix is the trough.

The trace of a covariance matrix is equal to the sum of the variances. We set the trace equal to the product of the order of the covariance matrix and the square of a positive scale parameter. The particular variances are set equal to the product of a simplex vector — which is non-negative and sums to 1 — and the scalar trace. In other words, each element of the simplex vector represents the proportion of the trace attributable to the corresponding variable.

A symmetric Dirichlet prior is used for the simplex vector, which has a single (positive) `concentration` parameter, which defaults to 1 and implies that the prior is jointly uniform over the space of simplex vectors of that size. If `concentration > 1`, then the prior mode corresponds to all variables having the same (proportion of total) variance, which can be used to ensure the the posterior variances are not zero. As the `concentration` parameter approaches infinity, this mode becomes more pronounced. In the unlikely case that `concentration < 1`, the variances are more polarized.

If all the variables were multiplied by a number, the trace of their covariance matrix would increase by that number squared. Thus, it is reasonable to use a scale-invariant prior distribution for the positive scale parameter, and in this case we utilize a Gamma distribution, whose `shape` and `scale` are both 1 by default, implying a unit-exponential distribution. Set the `shape` hyperparameter to some value greater than 1 to ensure that the posterior trace is not zero.

A one-by-one covariance matrix is just a variance and thus does not have `regularization` or `concentration` parameters, but does have `shape` and `scale` parameters for the prior standard deviation of that variable.

*See also: the vignette for* `stan_glmer`*, and the [Stan Modeling Language Users Guide and Reference Manual](http://mc-stan.org/documentation/)*