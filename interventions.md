Three interventions are currently available: [human mass drug administration](#human-mda), [pig oxfendazole treatment](#pig-oxfendazole-treatment), and [pig vaccination](#pig-vaccination). These interventions can be implemented alone or in combination.

#### Human MDA

##### Implementation

```r
do_mda(x, efficacy, coverage, min.age = 0, max.age = Inf)
```

##### Arguments

<table>
  <tr>
    <td><code>x</code></td>
    <td>Object of class <code>cystiSim</code></td>
  </tr>
  <tr>
    <td><code>efficacy</code></td>
    <td>Presumed efficacy of tapeworm treatment, expressed as a decimal value.</td>
  </tr>
  <tr>
    <td><code>coverage</code></td>
    <td>Presumed coverage of drug administration within eligible population, expressed as a decimal value.</td>
  </tr>
  <tr>
    <td><code>min.age</code></td>
    <td>Minimum age for MDA, in months. Defaults to <code>0</code>, i.e., no lower age limit.</td>
  </tr>
  <tr>
    <td><code>max.age</code></td>
    <td>Maximum age for MDA, in months. Defaults to <code>Inf</code>, i.e., no upper age limit.</td>
  </tr>
</table>

##### Details

* Eligible HT: have Taenia (mature, immature) and eligible age
* Effective treatment is randomized based on efficacy and coverage, within eligible group
* Both mature and immature TW die
* Time since infection set to zero
* Time since contamination set to one: initiates decay of environmental contamination

#### Pig oxfendazole treatment

##### Implementation

```r
do_oxf(x, efficacy, coverage, immunity = 3, min.age = 0, max.age = Inf)
```

#### Pig vaccination

##### Implementation

```r
do_vac(x, efficacy, coverage, interval = 4, immunity = Inf,
       min.age = 0, max.age = Inf)
```