Welcome to the **rstanarm** Wiki.

### Installation

For installation instructions see the [README](https://github.com/stan-dev/rstanarm/blob/master/README.md).


### About rstanarm

* **Description**

    **rstanarm** estimates pre-compiled regression models using the [**rstan**](https://github.com/stan-dev/rstan) package, which provides the R interface to the [Stan C++ library](https://github.com/stan-dev/stan) for Bayesian estimation. Users specify models via the customary R syntax with a `formula` and `data.frame` plus some additional arguments for priors. [[Continue reading...|Package description]]

* **Estimation algorithms**

   The modeling functions in the **rstanarm** package take an algorithm argument that can be one `sampling` (Markov Chain Monte Carlo), `meanfield` (Mean-field variational inference), `fullrank` (Full-rank variational inference), or `optimizing` (LBGFS optimization). [[Continue reading...|Estimation algorithms]]

* **Modeling functions**

   [[Overview of modeling functions|Modeling functions]]

* **Prior distributions**

   [[Overview of prior distributions|Prior distributions]]
   
### Report bugs or request features
To report a bug or request a feature please [submit an issue](https://github.com/stan-dev/rstanarm/issues).

### Contributing
If you are interested in contributing to the development of **rstanarm** please see the [[Contributing|Contributing to development]] page.