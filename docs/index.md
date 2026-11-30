---
title: layerbn
description: Layered Bayesian networks for cohort studies. You specify the order of the variables; layerbn learns the arcs from the data.
hide:
  - navigation
  - toc
---

<div class="lb-hero" markdown>
<div markdown>

<img class="lb-hero__logo" src="assets/logo.svg#only-light" alt="layerbn">
<img class="lb-hero__logo" src="assets/logo-dark.svg#only-dark" alt="layerbn">

# Layered Bayesian networks for cohort studies

<p class="lb-hero__lead">layerbn learns a Bayesian network from cohort data within an order
that you specify. You assign each variable to a layer, and arcs are only allowed from earlier
layers to the same or later layers. layerbn reports which arcs the data support, how stable
each arc is under resampling, and how much each variable is associated with the outcome.
The study is described in a spreadsheet; no programming is required.</p>

[Get started](start/first-run.md){ .md-button .md-button--primary }
[View an example report](generated/example-report.html){ .md-button target="_blank" }

</div>
<div class="lb-hero__figure" markdown>

![A layered network learned from the simulated example](assets/example-network.png)

</div>
</div>

<h2 class="lb-section-title">Why layers</h2>

<div class="lb-isnot" markdown>
<div markdown>

#### With layers

Variables are grouped in ordered layers, for example background, exposures, baseline
measures and outcome. An arc can only point **to the same layer or a later one**. The
assumptions are fixed before the analysis and can be reported in the methods section.

</div>
<div markdown>

#### Without layers

Unconstrained structure learning estimates the direction of each arc from the data. It can
produce an arc from an outcome at follow-up **to age at baseline**. Such a direction is an
artefact of the algorithm and is not interpretable.

</div>
</div>

<h2 class="lb-section-title">Workflow</h2>
<p class="lb-section-sub">Each analysis consists of three steps.</p>

<div class="lb-steps" markdown>
<div class="lb-step" markdown>

### Define the order

List the variables in <span class="lb-file">variables.xlsx</span> and assign each to a layer.
The workbook uses dropdown lists to prevent typing errors.

[Ordering variables →](guide/layers.md)

</div>
<div class="lb-step" markdown>

### Learn the network

`layerbn run` learns the network within the order and repeats the analysis on bootstrap
resamples to estimate the stability of each arc.

[Checking and running →](guide/check-run.md)

</div>
<div class="lb-step" markdown>

### Review the results

`report.html` contains all figures and tables, a description of how to read each, a draft
methods paragraph and an interactive explorer.

[Reading the results →](results/index.md)

</div>
</div>

<h2 class="lb-section-title">Output</h2>
<p class="lb-section-sub">Figures are saved as PNG and as PDF with editable text, and tables
as CSV and Excel. The report combines them in a single HTML file.</p>

<div class="grid cards lb-gallery" markdown>

-   ![Network](assets/example-network.png)

    **Network.** One row per layer, from top to bottom. Each variable shows its distribution,
    and each arc is labelled with its stability. [Details →](results/network-figure.md)

-   ![Arc stability](assets/example-stability.png)

    **Arc stability.** The percentage of bootstrap resamples in which each arc is learned.
    [Details →](results/stability.md)

-   ![Information about the outcome](assets/example-importance.png)

    **Information about a target.** The mutual information of each variable with the outcome,
    and the paths that connect them. [Details →](results/information.md)

-   ![Profiles](assets/example-profiles.png)

    **Profiles.** The probability of the outcome in groups that you define, with bootstrap
    intervals. [Details →](results/profiles-sweeps.md)

-   ![Sweep](assets/example-sweep.png)

    **Sweep.** The probability of the outcome across the range of one variable.
    [Details →](results/profiles-sweeps.md#sweeps)

-   ![Design](assets/example-design.png)

    **Design.** The layers and variables, drawn before any model is fitted.
    [Details →](guide/check-run.md)

</div>

<div class="lb-try" markdown>

## Try the example

```bash
python -m pip install "https://github.com/umcu/layerbn/archive/refs/heads/main.zip"
layerbn init my-study          # creates a project folder with simulated data
cd my-study
layerbn run --fast             # takes about 20 seconds
```

Open `results/report.html` in a browser. If you have not used a terminal before, see
[Start here](start/index.md) for step-by-step instructions for Windows and macOS.

</div>

<h2 class="lb-section-title">Documentation</h2>

<div class="grid cards lb-paths" markdown>

-   :material-rocket-launch-outline:{ .lg } **Getting started**

    Install layerbn and run the example study.

    [Start here](start/index.md)

-   :material-table-edit:{ .lg } **Analysing your own data**

    The six steps from a data file to a report.

    [Your own study](guide/index.md)

-   :material-chart-timeline-variant:{ .lg } **Interpreting results**

    What each figure and table shows, and its limitations.

    [Reading the results](results/index.md)

-   :material-book-open-variant:{ .lg } **Reference**

    All columns, settings, commands and functions.

    [Reference](reference/index.md)

</div>

!!! note "Interpretation"

    The network shows associations that the data support, arranged in the assumed order. It
    does not estimate causal effects. See [Interpreting the network](results/index.md).

<small>Developed by the Vascular Cognitive Impairment research group at UMC Utrecht. Networks
are fitted with [pyAgrum](https://pyagrum.gitlab.io/). Released under the MIT licence.
[How to cite](about/citing.md).</small>
