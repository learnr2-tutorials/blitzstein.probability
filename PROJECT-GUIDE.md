# Project guide: blitzstein.probability

`blitzstein.probability` is a learnr2 tutorial package with one tutorial
per chapter of *Introduction to Probability* (2nd edition, 2019) by
Joseph K. Blitzstein and Jessica Hwang, covering counting and story
proofs, conditional probability and Bayes’ rule, discrete and continuous
random variables, expectation and indicator bridges, moments and MGFs,
joint distributions, transformations and order statistics, conditional
expectation and Eve’s law, inequalities and limit theorems, Markov
chains, MCMC, and Poisson processes in R.

## Read first: making-tutorials

The rules for every tutorial live in
**[learnr2-tutorials/making-tutorials](https://github.com/learnr2-tutorials/making-tutorials)**
(locally:
[`../making-tutorials/`](https://learnr2-tutorials.github.io/making-tutorials/)):
its
[guide](https://github.com/learnr2-tutorials/making-tutorials/blob/main/guide.md)
and [style
rules](https://github.com/learnr2-tutorials/making-tutorials/blob/main/style.md).
Read them first. They are the default wherever this file is silent.

## The source

**[*Introduction to Probability*](https://probabilitybook.net)** (2nd
edition, 2019) by Joseph K. Blitzstein and Jessica Hwang (Chapman &
Hall/CRC). The book has no public source files;
`<https://probabilitybook.net>` serves a view-only Google Drive PDF
preview whose download permission is disabled by the owner.

**License: All rights reserved (Chapman & Hall/CRC, 2019; view-only PDF
online).**

**The guide’s *restate* rules apply** (§7, *The source’s license*).
Restate every chapter’s points in our own words and write original R
simulations, analytical checks, and graphics rather than copying prose,
code, or figures from the book. There is no license acknowledgment
sentence in Summary: the Introduction’s first sentence names the chapter
and links `<https://probabilitybook.net>`, and the Summary repeats that
link in the past tense.

Each chapter’s tutorial:

| \# | Directory | Chapter |
|----|----|----|
| 1 | `probability-and-counting` | Chapter 1: Probability and Counting |
| 2 | `conditional-probability` | Chapter 2: Conditional Probability |
| 3 | `random-variables` | Chapter 3: Random Variables and Their Distributions |
| 4 | `expectation` | Chapter 4: Expectation |
| 5 | `continuous-variables` | Chapter 5: Continuous Random Variables |
| 6 | `moments` | Chapter 6: Moments |
| 7 | `joint-distributions` | Chapter 7: Joint Distributions |
| 8 | `transformations` | Chapter 8: Transformations |
| 9 | `conditional-expectation` | Chapter 9: Conditional Expectation |
| 10 | `inequalities-limit-theorems` | Chapter 10: Inequalities and Limit Theorems |
| 11 | `markov-chains` | Chapter 11: Markov Chains |
| 12 | `markov-chain-monte-carlo` | Chapter 12: Markov Chain Monte Carlo |
| 13 | `poisson-processes` | Chapter 13: Poisson Processes |

## What this package sets

- **Package name:** `blitzstein.probability` takes lead author Joseph K.
  Blitzstein’s surname and `probability` from *Introduction to
  Probability*.
- **Computation and data:** Pure R, **tidyverse**, **broom**,
  **patchwork**, and **scales**, pairing exact analytical formulas
  ([`dbinom()`](https://rdrr.io/r/stats/Binomial.html),
  [`dhyper()`](https://rdrr.io/r/stats/Hypergeometric.html),
  [`pbirthday()`](https://rdrr.io/r/stats/birthday.html),
  [`pnorm()`](https://rdrr.io/r/stats/Normal.html),
  [`pgamma()`](https://rdrr.io/r/stats/GammaDist.html),
  [`dbeta()`](https://rdrr.io/r/stats/Beta.html), matrix powers) with
  reproducible Monte Carlo simulations (`set.seed(1)` stated in both the
  prompt and the answer chunk) and built-in R datasets
  ([`datasets::faithful`](https://rdrr.io/r/datasets/faithful.html),
  [`datasets::quakes`](https://rdrr.io/r/datasets/quakes.html)) where
  appropriate. Keep simulation counts around `10,000` to `50,000` draws
  so every tutorial renders in under 15 seconds with no `cache: true`.
- **Help-page exercises:** each of the first two tutorials (Chapters 1
  and 2) has exactly one help-page exercise (`?<function>`); Chapters 3
  to 13 have none.

## Departures from the guide

None.
