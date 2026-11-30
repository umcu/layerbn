# The interactive explorer

For each network, the run creates an interactive page next to the report:
`results/networks/<name>_explorer.html`. The page is a **single file** that opens in any
browser without Python or an internet connection, and can be shared with co-authors.

[:material-fullscreen: Open in full screen](../generated/example-explorer.html){ .md-button target="_blank" }

<iframe class="lb-embed" src="../../generated/example-explorer.html" title="Interactive network explorer" loading="lazy"></iframe>

| Action | Result |
| --- | --- |
| Click a state | Sets the state as evidence. All other distributions are updated to the posterior. The grey tick shows the prior. |
| ++shift++ + click another state | Sets evidence for "one of these states", for example one of two age groups. |
| Click the name of a variable | Shows its conditional probability table. |
| Clear evidence | Removes all evidence. |
| Find variable | Highlights a variable in a large network. |

Arcs are coloured by bootstrap stability, as in the network figure. Inference is exact
(variable elimination on the probability tables of the network) and runs in the browser.
The results are tested against pyAgrum.

!!! warning "Conditioning, not intervention"

    Setting a state shows the expected distributions for participants who *have* that state.
    It does not show the effect of *changing* the state. The arcs represent associations in
    the assumed order.

In Python, `study.explore("all_variables")` shows the same page in a notebook. See
[From Python](python.md).
