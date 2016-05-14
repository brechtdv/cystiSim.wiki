Some examples to get you started:

* [Single intervention](#single-intervention)
* [Single intervention (bis)](#single-intervention-bis)
* [Combining interventions](#combining-interventions)
* [Advanced settings](#advanced-settings)

#### Single intervention

```r
## load the package
library(cystiSim)

## we will use the built-in datasets
prevalence(pig_mbeya$cysti)
prevalence(man_mbeya$taenia)

## define transmission probabilities
ph2m <- 0.00015
pl2m <- 0.00011
m2p  <- 0.00011
e2p  <- 0.00028

## first initiate the `cystiSim` object
mod <- initiate(man_mbeya, pig_mbeya, ph2m, pl2m, m2p, e2p)

## update the model 240 cycles (=20 years)
## this is a burn-in period, needed to obtain steady state
mod <- update(mod, 240)

## apply mass drug administration
mod <- do_man_mda(mod, efficacy = 0.70, coverage = 0.80)

## update the model 120 more cycles (=10 years)
mod <- update(mod, 120)
```

```r
## plot the cycles
plot(mod, from = 200, start = 40)
```

[[https://raw.githubusercontent.com/brechtdv/cystiSim-examples/master/fig/mda.png]]


#### Single intervention (bis)

You can obtain the same result in more concise way, using the [`magrittr`](http://cran.r-project.org/web/packages/magrittr/index.html) package.

```r
## load the packages
library(cystiSim)
library(magrittr)

## we will use the built-in datasets
prevalence(pig_mbeya$cysti)
prevalence(man_mbeya$taenia)

## define transmission probabilities
ph2m <- 0.00015
pl2m <- 0.00011
m2p  <- 0.00011
e2p  <- 0.00028

## first initiate the `cystiSim` object
## .. then update the model 240 cycles (=20 years)
## .. then apply mass drug administration
## .. then update the model 120 more cycles (=10 years)
mod <-
initiate(man_mbeya, pig_mbeya, ph2m, pl2m, m2p, e2p) %>%
  update(240) %>%
  do_man_mda(efficacy = 0.70, coverage = 0.80) %>%
  update(120)
```

#### Combining interventions

You can combine interventions in a natural way. In this example we will combine pig oxfendazole treatment and pig vaccination, and apply both interventions three consecutive times, with an interval of four months.

```r
## load the packages
library(cystiSim)
library(magrittr)

## we will use the built-in datasets
prevalence(pig_mbeya$cysti)
prevalence(man_mbeya$taenia)

## define transmission probabilities
ph2m <- 0.00015
pl2m <- 0.00011
m2p  <- 0.00011
e2p  <- 0.00028

## first initiate the `cystiSim` object
## .. then update the model 240 cycles (=20 years)
## .. then apply three rounds of pig oxfendazole treatment and vaccination
##    with four months' intervals
## .. then update the model 120 more cycles (=10 years)
mod <-
initiate(man_mbeya, pig_mbeya, ph2m, pl2m, m2p, e2p) %>%
  ## burnin
  update(240) %>%

  ## treatment rounds
  do_pig_mda(efficacy = 1.00, coverage = 0.80) %>%
  do_pig_vac(efficacy = 1.00, coverage = 0.80) %>%

  update(4) %>%

  do_pig_mda(efficacy = 1.00, coverage = 0.80) %>%
  do_pig_vac(efficacy = 1.00, coverage = 0.80) %>%

  update(4) %>%

  do_pig_mda(efficacy = 1.00, coverage = 0.80) %>%
  do_pig_vac(efficacy = 1.00, coverage = 0.80) %>%

  ## final update
  update(120)
```

```r
## plot the cycles
plot(mod, from = 200, start = 40)
```
[[https://raw.githubusercontent.com/brechtdv/cystiSim-examples/master/fig/oxf-vac.png]]


#### Advanced settings

The [intervention functions](https://github.com/brechtdv/cystiSim/wiki/05-interventions) contain more advanced settings:
* min, max age
* immunity duration pig drug treatment
* immunity window pig vaccination
* ...