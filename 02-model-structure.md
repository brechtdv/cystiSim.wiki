cystiSim consists of 14 consecutive steps:

##### 1 &mdash; maturation of tapeworms present in previous cycle
Immature and mature tapeworms present in previous cycle become one month older.

##### 2 &mdash; immature tapeworms become infectious after 2 months and start contaminating environment

##### 3 &mdash; tapeworms die after 13 months and human becomes susceptible
At this stage, the decay of environmental contamination gets initiated.

##### 4 &mdash; exponential decay of environmental contamination
The decay probability is set at 26.8%, resulting in an 80% reduction after 6 months. At 9 months, environmental contamination is set to zero.

##### 5 &mdash; new HT, based on slaughtered infectious pigs of previous cycle
See [man to pig transmission](https://github.com/brechtdv/cystiSim/wiki/man-to-pig-transmission).

##### 6 &mdash; remove slaughtered pigs of previous cycle

##### 7 &mdash; maturation of cysts present in previous cycle

##### 8 &mdash; immature cysts become infectious after 3 months

##### 9 &mdash; new PI, based on HT & ENVIR of previous cycle
See [pig to man transmission](https://github.com/brechtdv/cystiSim/wiki/pig-to-man-transmission).

##### 10 &mdash; slaughter pigs of previous cycle

##### 11 &mdash; ageing of pigs not slaughtered in current cycle

##### 12 &mdash; waning of immunity of pigs not slaughtered in current cycle

##### 13 &mdash; update 'time_since_vaccination' counter for vaccinated pigs

##### 14 &mdash; birth of new pigs
