The two main agents (model entities) in `cystiSim` are pigs and humans. Each of these agents are characterized by a set of individual properties (state variables).

#### Pigs

<table>
  <tr>
    <td><code>age</code></td>
    <td>Age of the pig in months</td>
  </tr>
  <tr>
    <td><code>cysti</code></td>
    <td>Is the pig infected with mature cysts?</td>
  </tr>
  <tr>
    <td><code>cysti_immature</code></td>
    <td>Is the pig infected with immature cysts?</td>
  </tr>
  <tr>
    <td><code>time_since_infection</code></td>
    <td>Time in months since initial infection</td>
  </tr>
  <tr>
    <td><code>intensity</code></td>
    <td>Level of infection intensity (high or low)</td>
  </tr>
  <tr>
    <td><code>immunity</code></td>
    <td>Immunity 'counter'</td>
  </tr>
  <tr>
    <td><code>time_since_vaccination</code></td>
    <td>Time since vaccination 'counter'</td>
  </tr>
  <tr>
    <td><code>slaughtered</code></td>
    <td>Is the pig slaughtered?</td>
  </tr>
</table>

#### Humans

<table>
  <tr>
    <td><code>age</code></td>
    <td>Age of the human in months</td>
  </tr>
  <tr>
    <td><code>sex</code></td>
    <td>Sex of the human</td>
  </tr>
  <tr>
    <td><code>taenia</code></td>
    <td>Is the human infected with mature <i>Taenia</i>?</td>
  </tr>
  <tr>
    <td><code>taenia_immature</code></td>
    <td>Is the human infected with immature <i>Taenia</i>?</td>
  </tr>
  <tr>
    <td><code>time_since_infection</code></td>
    <td>Time in months since initial infection</td>
  </tr>
  <tr>
    <td><code>environment</code></td>
    <td>Is the human environment contaminated?</td>
  </tr>
  <tr>
    <td><code>time_since_contamination</code></td>
    <td>Time in months since environmental contamination </td>
  </tr>
</table>