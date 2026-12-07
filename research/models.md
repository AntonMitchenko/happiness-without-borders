# Mathematical Models of Migration and Happiness

Draft formulations for the project. Related: [ideas.md](ideas.md) · [ideas-feedback.md](ideas-feedback.md) · [literature](../literature/README.md)

## 1. Gravity Model of Migration

$$
M_{ij} = K \frac{P_i^\alpha P_j^\beta}{D_{ij}^\gamma}
$$

- $M_{ij}$ — migration flow from country $i$ to country $j$.
- $P_i, P_j$ — populations of the origin and destination countries.
- $D_{ij}$ — distance between countries.
- $K, \alpha, \beta, \gamma$ — model parameters.

## 2. Random Utility Model

$$
U_{ic} = \beta^\top X_{ic} + \varepsilon_{ic}
$$

- $U_{ic}$ — utility of country $c$ for individual $i$.
- $X_{ic}$ — individual and destination-specific features.
- $\beta$ — estimated coefficients.
- $\varepsilon_{ic}$ — unobserved random component.

### Deterministic utility

$$
V_{ic} = \beta^\top X_{ic}
$$

### Destination choice probability (multinomial logit)

$$
P_{ic} = \frac{\exp(V_{ic})}{\sum_{j \in C_i} \exp(V_{ij})}
$$

- $C_i$ — set of destinations available to individual $i$.
- $P_{ic}$ — probability of choosing country $c$.

This probability follows under the standard assumption of independent, identically distributed type-I extreme-value utility errors.

## 3. Proposed Happiness Prediction Model

$$
\widehat{H}_{i,c,t} = f(X_i, X_c, X_{ic}, t)
$$

- $X_i$ — individual characteristics.
- $X_c$ — country-level characteristics.
- $X_{ic}$ — individual-country compatibility features.
- $t$ — time since migration.
- $\widehat{H}_{i,c,t}$ — predicted life satisfaction.
- $f$ — function estimated from data.

### Predicted change in life satisfaction

$$
\widehat{\Delta H}_{i,c,t} = \widehat{H}_{i,c,t} - H_{i,0}
$$

Here, $H_{i,0}$ is observed life satisfaction before migration.

## 4. Weighted Country Compatibility Score

$$
S_{ic} = \frac{\sum_{k=1}^{n} w_{ik}s_{ck}}{\sum_{k=1}^{n} w_{ik}}
$$

- $S_{ic}$ — compatibility score of country $c$ for individual $i$.
- $w_{ik}$ — importance of factor $k$ to individual $i$.
- $s_{ck}$ — normalized country score for factor $k$.
- $n$ — number of factors.

Assume nonnegative weights with a strictly positive sum and comparable factor scales. This is a heuristic ranking, not an empirically validated happiness prediction model.

### Optimal destination according to predicted happiness

$$
c_i^*(t) = \operatorname*{arg\,max}_{c \in C_i} \widehat{H}_{i,c,t}
$$

The happiness prediction and compatibility models are proposed project formulations, not established empirical results. Predictions for unchosen destinations require careful treatment of selection bias and counterfactual uncertainty.
