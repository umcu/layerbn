# Arc stability

The **stability** of an arc is the proportion of bootstrap resamples in which the learned
network contains the arc. In each resample, participants are drawn with replacement, and the
structure and probability tables are learned again with the same rules and bins.

<figure markdown>
![Arc stability](../assets/example-stability.png)
<figcaption>All arcs learned in at least one resample, with the proportion of resamples that
contain each arc. The bar colour shows whether the arc is also in the network learned from the
complete data.</figcaption>
</figure>

<div class="lb-isnot" markdown>
<div markdown>

#### Stability is

A measure of how sensitive the presence of an arc is to **the selection of participants**,
for the learning algorithm and settings used.

</div>
<div markdown>

#### Stability is not

- a p-value, or the probability that the arc exists;
- an effect size;
- independent of the settings. Bins, score, maximum number of parents, search algorithm and
  sample size all affect it.

</div>
</div>

!!! warning "No threshold"

    There is no stability threshold above which an arc can be considered real. Report the
    stability of each arc that you discuss. Reporting only arcs above a threshold hides the
    number of arcs close to it.

## Factors that affect stability

- **Alternative arcs.** If two correlated variables can each explain a third variable, each
  arc may be learned in about half of the resamples. This does not mean that either variable
  is unimportant; the information is shared between them.
- **Strongly correlated variables**, such as two measurements of the same quantity, are
  almost always connected. This is expected and is not a finding.
- **`In network` and `Frequency`.** `In network` shows whether the arc is in the network
  learned from the complete data. `Frequency` is the proportion of resamples that contain the
  arc. An arc can be in the network and have a low frequency, or the reverse. Report the
  frequency.
- **Failed fits** are counted as resamples without arcs, and the report states how many fits
  failed. Many failed fits indicate that there are too few data for the settings.
- **The number of resamples** determines the precision. At a stability of 50%, the standard
  error is about 5 percentage points with 100 resamples and about 11 percentage points with
  20 resamples.
