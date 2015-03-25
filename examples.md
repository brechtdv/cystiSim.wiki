Some examples to get you started:

* [Single intervention](#Single-intervention)
* [Single intervention](#Single-intervention-bis)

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
mod <- update(mod, 240)

## apply mass drug administration
mod <- do_mda(mod, efficacy = 0.70, coverage = 0.80)

## update the model 120 more cycles (=10 years)
mod <- update(mod, 120)

## plot the cycles
plot(mod, from = 200, start = 40)
```

[[https://raw.githubusercontent.com/brechtdv/cystiSim-examples/master/fig/mda.png]]


#### Single intervention (bis)

You can obtain the same result in more concise way, using the [`magrittr`](http://cran.r-project.org/web/packages/magrittr/index.html) package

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
  do_mda(efficacy = 0.70, coverage = 0.80) %>%
  update(120)

## plot the cycles
plot(mod, from = 200, start = 40)
```