The two main agents (model entities) in `cystiSim` are pigs and humans. Each of these agents is characterized by a set of individual properties (state variables).

#### Pigs

* `age`  
age of the pig in months

* `cysti`  
is pig infected with mature cysts?

* `cysti_immature`  
is pig infected with mature cysts?

* `time_since_infection`  
time in months since initial infection

* `intensity`  
level of infection intensity (high or low)

* `immunity`  
immunity 'counter'

* `time_since_vaccination`  
time since vaccination 'counter'

* `slaughtered`  
is pig slaughtered?

#### Humans

* `age`  
age of the human in months

* `sex`  
sex of the human

* `taenia`  
is human infected with mature _Taenia_?

* `taenia_immature`  
is human infected with immature _Taenia_?

* `time_since_infection`  
time in months since initial infection

* `environment`  
is human environment contaminated?

* `time_since_contamination`  
time in months since environmental contamination 