# About layerbn

layerbn learns Bayesian networks from cohort data within an order of the variables that you
specify. It can be used for any study in which the variables can be arranged in ordered
layers, with one or more outcomes in the last layer.

<div class="grid cards" markdown>

-   :material-cogs:{ .lg } [**How it works**](how-it-works.md)

    The steps of `layerbn run`, from the input files to the report.

-   :material-format-quote-close:{ .lg } [**Citing layerbn**](citing.md)

    The DOI and the information to include in the methods section.

-   :material-update:{ .lg } [**Upgrading from version 2**](upgrading.md)

    Converting a `spec.yml` file, and changes in the results.

-   :material-history:{ .lg } [**Changelog**](changelog.md)

    Changes in each version.

</div>

## Authors

layerbn was developed in the
[Vascular Cognitive Impairment (VCI) research group](https://research.umcutrecht.nl/research-groups/vascular-cognitive-impairment-vci/)
at UMC Utrecht, department of Neurology and Neurosurgery. This project was led by
[Malin Overmars, PhD](https://research.umcutrecht.nl/researchers/malin-overmars/). It was first
used in a vascular cognitive impairment cohort, and was released as `vcibayes` up to
version 1.2.1.

Networks are fitted with [pyAgrum](https://pyagrum.gitlab.io/). layerbn is released under the
[MIT licence](https://github.com/umcu/layerbn/blob/main/LICENSE).
