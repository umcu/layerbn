# Citing layerbn

If you use layerbn in a publication, cite the software. The concept DOI refers to all
versions:

> Overmars M. *layerbn: layered Bayesian networks for cohort studies* (version 3.0.0).
> Zenodo. [doi:10.5281/zenodo.17302710](https://doi.org/10.5281/zenodo.17302710)

State the version that you used. It is listed at the end of each report. The complete
citation metadata are in
[`CITATION.cff`](https://github.com/umcu/layerbn/blob/main/CITATION.cff), which GitHub uses
for the "Cite this repository" button.

Also cite [pyAgrum](https://pyagrum.gitlab.io/), which performs the structure learning and
inference.

## Methods section

Each report contains a draft methods paragraph based on the settings. It states the number
of participants, the layers, the score and search algorithm, the bins, the number of
resamples and the seed. The checklist in [Report](../guide/reporting.md) lists the
information that readers need to assess and reproduce the analysis.
