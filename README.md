# Oligopod

[Oligopod home](https://oligopod.github.io/) · [Package guide](https://oligopod.github.io/ioverse/) · [Merger case studies](https://oligopod.github.io/ioverse/case-studies.html) · [Economic proofs](https://oligopod.github.io/ioverse/lean/)

*One market. Many models.*

oligopod is an ecosystem for modeling imperfect competition in R. It brings together seven packages for industrial organization. Choose a model, calibrate it to market data and compare the outcomes of alternative policies or changes in ownership.

| Package | Use it to |
| --- | --- |
| antitrust | Calibrate demand and simulate horizontal mergers under alternative models of competition. |
| coordination | Explore price leadership and coordinated effects. |
| vertical | Analyze vertical and hybrid mergers. |
| trade | Simulate tariffs and quotas. |
| financial | Analyze how mergers affect default risk, bank rates and liquidity pooling. |
| competitiontoolbox | Run simulations through a graphical interface. |
| antitrustBayes | Estimate posterior distributions of merger effects and compare models of conduct. |

## Installation

Check the [package dashboard](https://oligopod.r-universe.dev/packages) for available builds. The following commands set repositories for the current R session and install the graphical interface with its required modeling packages.

```r
options(repos = c(
  oligopod = "https://oligopod.r-universe.dev",
  CRAN = "https://cloud.r-project.org"
))
install.packages("competitiontoolbox")
```

For the core modeling package alone, use `install.packages("antitrust")`.

For debt and bank merger models, use `install.packages("financial")`. The examples use supplied data and require no Stan installation.

### Bayesian extension

Install the extension separately. Include the Stan repository for CmdStanR.

```r
install.packages("antitrustBayes", repos = c(
  getOption("repos"), Stan = "https://stan-dev.r-universe.dev"
))
```

Running Stan models also requires [CmdStan and a compatible C++ toolchain](https://mc-stan.org/cmdstanr/articles/cmdstanr.html).

## About this registry

The entries in [packages.json](packages.json) follow the default branches of the seven upstream repositories. Builds can change between CRAN releases. Record exact versions and source commits for replication. Report package issues in the corresponding upstream repository.
