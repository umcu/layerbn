# The results folder

```
results/
  report.html
  figures/    design, bins, network_<name>, stability_<name>,
              importance_<name>_<target>, profiles, sweep, network_comparison  (.png and .pdf)
  tables/     design, bins, arcs_<name>, importance_<name>, profiles, sweep,
              network_comparison  (.csv), and tables.xlsx with all of them
  networks/   <name>.bifxml, <name>_explorer.html
  inputs/     settings.yml, variables.xlsx, run_info.json
```

The `arcs_<name>` table has one row for each arc learned in at least one resample, with the
parent, the child, their layers, the proportion of resamples that contain the arc
(`Frequency`), whether the arc is in the network learned from the complete data
(`In network`), and the mutual information in bits. The `bins` table lists the bin labels and
the exact bin edges.

## The explorer

`<name>_explorer.html` shows the network as an interactive page. It is a single file that
opens in any browser without Python or an internet connection. Each node shows the
distribution of its variable. Click a state to set it as evidence; hold Shift (or Ctrl/Cmd)
to add another state of the same variable ("one of these states"). All other distributions
are updated to the posterior, and the prior is shown as a tick mark. Click the name of a
variable to show its conditional probability table. Arcs are coloured by bootstrap
stability. Inference is exact (variable elimination on the probability tables of the network)
and is tested against pyAgrum.

See [The interactive explorer](../guide/explorer.md).
