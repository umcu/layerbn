# Comparing networks

If you fit [several networks](../guide/networks.md), for example with and without a layer,
the report shows the stability of each arc in each network.

| Observation | Possible interpretation |
| --- | --- |
| An arc is stable in both networks | The arc does not depend on the layer that was left out. |
| An arc is only present without the layer, or a variable has new parents | The layer explains the association, for example as a mediator or a common cause. |
| A dash | The arc was not learned in any resample, or it is not possible because a variable was left out. |

!!! note "Descriptive comparison"

    layerbn does not test differences in stability between networks.
