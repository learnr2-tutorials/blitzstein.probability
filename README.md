
<!-- README.md is generated from README.Rmd. Edit ONLY this file if you need to make a change in README.md. But, after you edit it, you run `rmarkdown::render("README.Rmd")` in order to create the new README.md, which is the thing which is actually used. -->

# Introduction to Probability (2e) Tutorials

<!-- badges: start -->

[![R build
status](https://github.com/learnr2-tutorials/blitzstein.probability/workflows/R-CMD-check/badge.svg)](https://github.com/learnr2-tutorials/blitzstein.probability/actions)
<!-- badges: end -->

Package website:
<https://learnr2-tutorials.github.io/blitzstein.probability/>

## About this package

**blitzstein.probability** is a collection of tutorials, one per
chapter, accompanying [*Introduction to
Probability*](https://probabilitybook.net) (2nd edition, 2019) by Joseph
K. Blitzstein and Jessica Hwang. Students work through each chapter’s
counting stories, conditional probability, discrete and continuous
distributions, expectation and indicator variables, moments, joint
distributions, transformations, conditional expectation, limit theorems,
Markov chains, MCMC, and Poisson processes in R, using AI to build an
analysis in their own Quarto document. Built with
**[learnr2](https://github.com/PPBDS/learnr2)**.

## Installation

``` r
remotes::install_github("learnr2-tutorials/blitzstein.probability", dependencies = TRUE)
```

## Suggested paths

- **Full probability sequence:** Tutorials 1 through 13 in order from
  counting and conditioning through discrete and continuous
  distributions, moments, joint transformations, conditional
  expectation, limit theorems, Markov chains, MCMC, and Poisson
  processes.
- **One-semester core probability:** Tutorials 1 through 10 covering
  counting, conditional probability, named distributions, expectation,
  moments, joint distributions, transformations, conditional
  expectation, and the Law of Large Numbers and Central Limit Theorem.
- **Stochastic processes and simulation:** Tutorials 1 through 5
  followed by Tutorials 9, 11, 12, and 13 for courses emphasizing
  conditioning, Markov chains, Metropolis-Hastings and Gibbs sampling,
  and Poisson arrival processes.

## Tutorials

    learnr2::run_tutorial(name = "probability-and-counting",
                         package = "blitzstein.probability")

- *Probability and Counting* (“probability-and-counting”). Chapter 1.
- *Conditional Probability* (“conditional-probability”). Chapter 2.
- *Random Variables and Their Distributions* (“random-variables”).
  Chapter 3.
- *Expectation* (“expectation”). Chapter 4.
- *Continuous Random Variables* (“continuous-variables”). Chapter 5.
- *Moments* (“moments”). Chapter 6.
- *Joint Distributions* (“joint-distributions”). Chapter 7.
- *Transformations* (“transformations”). Chapter 8.
- *Conditional Expectation* (“conditional-expectation”). Chapter 9.
- *Inequalities and Limit Theorems* (“inequalities-limit-theorems”).
  Chapter 10.
- *Markov Chains* (“markov-chains”). Chapter 11.
- *Markov Chain Monte Carlo* (“markov-chain-monte-carlo”). Chapter 12.
- *Poisson Processes* (“poisson-processes”). Chapter 13.
