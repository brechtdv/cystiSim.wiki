Four interventions are currently available: [human mass drug administration](#human-mda) (eg, using praziquantel or niclosamide), [pig mass drug administration](#pig-mda) (eg, using oxfendazole), [pig vaccination](#pig-vaccination), and combined [pig mass drug administration and vaccination](#pig-mda-and-vaccination). These interventions can be implemented alone or in combination.

#### Human MDA

##### Implementation

```r
do_man_mda(x, coverage, efficacy, min.age = 0, max.age = Inf)
```

##### Arguments

<table>
  <tr>
    <td><code>x</code></td>
    <td><code>cystiRun</code> object.</td>
  </tr>
  <tr>
    <td><code>coverage</code></td>
    <td>Presumed coverage of drug treatment within eligible population, expressed as a decimal value.</td>
  </tr>
  <tr>
    <td><code>efficacy</code></td>
    <td>Presumed efficacy of drug treatment, expressed as a decimal value.</td>
  </tr>
  <tr>
    <td><code>min.age</code></td>
    <td>Minimum age for MDA, in months. Defaults to <code>1</code>, i.e., no lower age limit</td>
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

#### Pig MDA

##### Implementation

```r
do_pig_mda(x, coverage, efficacy, immunity = 3, min.age = 1, max.age = Inf)
```

##### Arguments

<table>
  <tr>
    <td><code>x</code></td>
    <td><code>cystiRun</code> object.</td>
  </tr>
  <tr>
    <td><code>coverage</code></td>
    <td>Presumed coverage of drug administration within eligible population, expressed as a decimal value.</td>
  </tr>
  <tr>
    <td><code>efficacy</code></td>
    <td>Presumed efficacy of drug treatment, expressed as a decimal value.</td>
  </tr>
  <tr>
    <td><code>immunity</code></td>
    <td>Presumed duration of immunity following drug treatment of an infected pig. Defaults to <code>3</code> months.</td>
  </tr>
  <tr>
    <td><code>min.age</code></td>
    <td>Minimum age for MDA, in months. Defaults to <code>1</code> month.</td>
  </tr>
  <tr>
    <td><code>max.age</code></td>
    <td>Maximum age for MDA, in months. Defaults to <code>Inf</code>, i.e., no upper age limit.</td>
  </tr>
</table>

##### Details

* Eligible PC: have cyst (mature, immature) and eligible age
* Effective treatment is randomized based on coverage and efficacy, within eligible group
* Both mature and immature cysts die
* Immunity is generated for treated positive pigs (mature & immature)
* Intensity and time since infection set to zero

#### Pig Vaccination

##### Implementation

```r
do_pig_vac(x, coverage, efficacy, immunity = Inf, interval = 4,
           min.age = 1, max.age = Inf)
```

##### Arguments

<table>
  <tr>
    <td><code>x</code></td>
    <td><code>cystiRun</code> object.</td>
  </tr>
  <tr>
    <td><code>coverage</code></td>
    <td>Presumed coverage of vaccination within eligible population, expressed as a decimal value.</td>
  </tr>
  <tr>
    <td><code>efficacy</code></td>
    <td>Presumed efficacy of vaccine, expressed as a decimal value.</td>
  </tr>
  <tr>
    <td><code>immunity</code></td>
    <td>Presumed duration of immunity following successful vaccination. Defaults to <code>Inf</code>.</td>
  </tr>
  <tr>
    <td><code>interval</code></td>
    <td>Maximum interval between two consecutive shots for immunity. Defaults to 4 months.</td>
  </tr>
  <tr>
    <td><code>min.age</code></td>
    <td>Minimum age for vaccination, in months. Defaults to <code>1</code> month.</td>
  </tr>
  <tr>
    <td><code>max.age</code></td>
    <td>Maximum age for vaccination, in months. Defaults to <code>Inf</code>, i.e., no upper age limit.</td>
  </tr>
</table>

##### Details

* Eligible PC: has eligible age
* Effective vaccination is randomized based on coverage and efficacy, within eligible group
* If first vaccination or previous vaccination more than <code>interval</code> months ago, time since vaccination gets set to <code>interval+1</code>; this counter will be decreased by 1 step at each iteration
* Immunity is generated for pigs that were vaccinated less than <code>interval</code> months ago

#### Pig MDA and vaccination

##### Implementation

```r
do_pig_mda_vac(x, coverage, efficacy.mda, efficacy.vac,
               immunity.mda = 3, immunity.vac = Inf, interval = 4,
               min.age = 1, max.age = Inf)
```

##### Arguments

<table>
  <tr>
    <td><code>x</code></td>
    <td><code>cystiRun</code> object.</td>
  </tr>
  <tr>
    <td><code>coverage</code></td>
    <td>Presumed coverage within eligible population, expressed as a decimal value.</td>
  </tr>
  <tr>
    <td><code>efficacy.mda</code></td>
    <td>Presumed efficacy of drug treatment, expressed as a decimal value.</td>
  </tr>
  <tr>
    <td><code>efficacy.vac</code></td>
    <td>Presumed efficacy of vaccination, expressed as a decimal value.</td>
  </tr>
  <tr>
    <td><code>immunity.mda</code></td>
    <td>Presumed duration of immunity following drug treatment of an infected pig. Defaults to <code>3</code> months.</td>
  </tr>
  <tr>
    <td><code>immunity.vac</code></td>
    <td>Presumed duration of immunity following successful vaccination. Defaults to <code>Inf</code>.</td>
  </tr>
  <tr>
    <td><code>interval</code></td>
    <td>Maximum interval between two consecutive shots for immunity. Defaults to <code>4</code> months.</td>
  </tr>
  <tr>
    <td><code>min.age</code></td>
    <td>Minimum age for interventions, in months. Defaults to <code>1</code> month.</td>
  </tr>
  <tr>
    <td><code>max.age</code></td>
    <td>Maximum age for interventions, in months. Defaults to <code>Inf</code>, i.e., no upper age limit.</td>
  </tr>
</table>

##### Details

* Same assumptions as [do_pig_mda](#pig-mda) and [do_pig_vac](#pig-vaccination)
* Selected animals receive for both interventions, reflecting the perfect correlation between coverage for MDA and vaccination