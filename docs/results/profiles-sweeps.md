# Profiles and sweeps

## Profiles

A profile sets some variables to specified values and computes the probability of the
targets from the network. Variables that are not part of the profile are **not fixed**; the
network averages over them. The result is a conditional probability in the learned model
for participants with these values.

<figure markdown>
![Profiles](../assets/example-profiles.png)
</figure>

- **The interval** ranges from the 2.5th to the 97.5th percentile over the bootstrap
  resamples. Because both the structure and the tables are learned again in each resample,
  the interval includes the uncertainty about both. It is not a confidence interval for a
  causal effect.
- **Values are assigned to bins.** `AGE: 50` refers to the bin that contains 50, and the
  report lists that bin. If the bin is wide, the profile applies to all participants in it.
- **Rare combinations** of values may be supported by few or no participants. The network
  still returns a probability, but it is then based on the model rather than on the data.

## Sweeps

A sweep varies one variable across its states while the other variables in the profile are
fixed. It shows how the probability of the targets differs **between participants** who
differ in that variable and have the same values for the fixed variables.

<figure markdown>
![Sweep](../assets/example-sweep.png)
</figure>

!!! warning "Conditioning, not intervention"

    A sweep does not show the effect of changing the variable.

- **Fix only variables in earlier layers** than the varied variable. A fixed variable
  between the varied variable and the target blocks the path and makes the curve flatter.
  The run reports this when it occurs.
- **A flat curve with a narrow band is a valid result.** It shows that, given the fixed
  values, the target does not depend on this variable in the model.
