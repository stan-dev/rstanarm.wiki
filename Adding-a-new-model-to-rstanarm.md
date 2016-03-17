# Introduction

Adding a new model to the **rstanarm** package is not difficult, but it is tedious to make all the necessary changes to all the required files that are spread throughout the **rstanarm** package. The following attempts to enumerate all these details, using the multinomial probit model as an example.

# Steps 

## Step 1: Identify the R function to emulate

The first step is to locate an existing function in R or an R package that you want to emulate in **rstanarm**. In fact, **rstanarm** abides by the principle that the `stan_foo` function should specify the same likelihood of the data as the `foo` function. Moreover, the core arguments of the `foo` function that are necessary to specify the likelihood of the data should be arguments of the `stan_foo` function with the same names, defaults, and ordering. In this example, we want to emulate the `mnp` function in the **MNP** package, whose arguments are
```{r}
> args(MNP::mnp)
function (formula, data = parent.frame(), choiceX = NULL, cXnames = NULL, 
    base = NULL, latent = FALSE, invcdf = FALSE, trace = TRUE, 
    n.draws = 5000, p.var = "Inf", p.df = n.dim + 1, p.scale = 1, 
    coef.start = 0, cov.start = 1, burnin = 0, thin = 0, verbose = FALSE) 
```
Consequently, when I create a stan_mnp.R function in the R/ subdirectory of the **rstanarm** package, I start with
```{r}
stan_mnp <- function(formula, data = parent.frame(), choiceX = NULL, cXnames = NULL, 
                     base = NULL, trace = TRUE, ...) # there will be more arguments
```
In the **rstanarm** package, we position the `...` to divide the arguments that we adopt from the emulated function from the arguments we add, which often pertain to the priors and cannot be abbreviated when called. In addition, the `...` serves an important purpose because any additional arguments are passed on to the underlying fitting function in the **rstan** package, which is usually `sampling`. For example, the user could request 8 chains by calling `stan_mnp` with `chains = 8` and `chains` will be passed onto `sampling`.

## Step 2: Parse the data in exactly the same way as the emulated function

In order to guarantee that the likelihood of the data is the same in `stan_mnp` as in `mnp`, it is necessary for `stan_mnp` to parse the data exactly like `mnp` does. The easiest way to do so is often to call a minimal version of the emulated function, and this approach is all-but-necessary when the emulated function calls unexported functions to parse the data like `mnp` does. Consequently, the first few lines of `stan_mnp` employ the usual R trick of creating a `model.frame`, changing the symbol name of the function to be evaluated, and `NULL`ifying unnecessary arguments.
```{r}
  if (!requireNamespace("MNP"))
    stop("the 'MNP' package must be installed to use 'stan_mnp'")
  
  mf <- match.call(expand.dots = FALSE)
  m <- match(c("formula", "data", "choiceX", "cXnames", "base"), 
             names(mf), nomatch = 0L)
  mf <- mf[c(1L, m)]
  mf[[1L]] <- quote(MNP::mnp)
  mf$n.draws <- 0L
  mf <- eval(mf, parent.frame())
```
At this point the `mf` object is the list documented in the Value section of `help(mnp)` but its `param` element is a matrix with zero rows because I specified `n.draws = 0` in the call to `mnp`. At this point, I can use the `x`, `y`, and other elements of the `mf` list inside `stan_mnp`.

In this case, the Stan program will need the data in a somewhat different format, so further processing is necessary. However, it is good for `x` and `y` to be available in the original format for post-estimation functions.

## Step 3: Hand-off to a `.fit` workhorse function

Many model-fitting functions in the **stats** package that come with R have a high-level version of the function that takes a `formula`, a `data.frame`, etc. and a low-level version of the function suffixed with `.fit` that is more intended for programmers and inputs an outcome vector, a design matrix, etc. For example, there is `glm` and `glm.fit`. The same convention is adopted in the **rstanarm** package, even if the function being emulated does not have an exported `.fit` counterpart (as is the case with `mnp`). Thus, I create a `stan_mnp.fit` function whose initial arguments are
```{r}
stan_mnp.fit <- function(y, X, ...) { # there will be more arguments
  stopifnot(is.matrix(X), is.vector(y), 
            all(y == as.integer(y)), length(y) == nrow(X))
}
```
The `stan_mnp.fit` function will ultimately call the appropriate fitting function in the **rstan** package and return a `stanfit` object to the calling function, which is usually `stan_mnp`. Since there is no `mnp.fit` function in the **MNP** package, we have more freedom to specify the required form of the arguments to the `stan_mnp.fit` function.

## Step 4: Write the Stan program

At this point, we are ready to write a Stan program for this model, which will define what objects the `stan_mnp.fit` function will need to pass to the `data` block. Some general rules for writing Stan programs that go into the **rstanarm** package are

1. Put the Stan program into the exec/ subdirectory of the **rstanarm** package and use a .stan extension
2. As much as possible, utilize custom functions that are defined in the `functions` block of the Stan function because custom functions can (and must) be tested in R using the `expose_stan_functions` function in the **rstan** package. See below for details on that.
3. As much as possible, utilize include directives in the Stan program that point to re-usable chunks of Stan syntax, such as `#include 'make_eta.stan'` which forms the linear predictor in a generalized linear model.
4. If you need to make a new re-usable chunk of Stan syntax, put it under inst/chunks and use a .stan extension.
5. Try to make the Stan program as general as possible, sacrificing readability if necessary.
6. Calculate the sample average of the posterior predictive distribution in generated quantities.

## Step 5: Create a `stanreg` object

The `stan_mnp.fit` function will return an object of S4 class `stanfit` which is defined in the **rstan** package. The `stan_mnp` function needs to take the `stanfit` object and use it to create a `stanreg` object which is an S3 class. This should be similar to the `stanreg` object produced by `stan_glm` and / or similar to the object produced by the emulated function. In particular, it has list elements for ...

## Step 6: Modify the `print` method for a `stanreg` object

There is a `print` method for a `stanreg` object that uses branch logic to customize the output depending on what model-fitting function estimated it. In general, the output of `print.stanreg` should resemble the output when `print` or `summary` is called on an object produced by the emulated function but there can be less or more output. In this case, the `summary` method for an object produced by `MNP::mnp` separates the summary of the coefficients from the summary of the variance-covariance matrix of the errors, so we do the same.

## Step 7: Deal with `predict` and / or `posterior_predict`

## Step 8: Deal with `log_lik` and `loo`

## Step 9: Write documentation

We use the **roxygen2** package, so the documentation is embedded in the .R files. See the [documentation](http://r-pkgs.had.co.nz/man.html) for the **roxygen2** package. If you need to use or create any snippets, they are in the man-roxygen/ subdirectory.

## Step 10: Write a vignette

There are many examples in the vignettes/ subdirectory. We use the html_vignette format for output.

## Step n: Write the rest of this wiki page
