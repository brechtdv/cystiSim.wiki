Four interventions are currently available: human mass drug administration, pig oxfendazole treatment, and pig vaccination. These interventions can be implemented alone or in combination.

#### Human MDA

##### Implementation

```r
do_mda(x, efficacy, coverage, min.age = 0, max.age = Inf)
```

##### Arguments

<table>
  <tr>
    <td><code>x</code></td>
    <td>object of class <code>cystiSim</code></td>
  </tr>
  <tr>
    <td><code>efficacy</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>coverage</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>min.age</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>max.age</code></td>
    <td></td>
  </tr>
</table>

##### Details

* Eligible HT: have Taenia (mature, immature) and eligible age
* Effective treatment is randomized based on efficacy and coverage, within eligible group
* Both mature and immature TW die
* Time since infection set to zero
* Time since contamination set to one: initiates decay of environmental contamination

#### Pig oxfendazole treatment

#### Pig vaccination