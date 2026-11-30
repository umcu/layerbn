# Information about a target

**Mutual information** (MI) is the reduction in uncertainty about one variable when another
variable is known, in bits, in the distribution of the fitted network. It is zero if the
variables are independent in the network and increases with the strength of the dependence.
MI is symmetric.

<figure markdown>
![Information about the outcome](../assets/example-importance.png)
<figcaption>All variables ranked by their mutual information with the outcome. The colour
shows the relation of each variable to the outcome in the learned structure.</figcaption>
</figure>

## Relation to the target

MI includes information that is transmitted **through other variables**. A variable can
therefore have a high MI without being connected to the target. The table also lists the
relation of each variable to the target and the number of arcs between them:

| Relation | Meaning |
| --- | --- |
| `parent` | An arc points from the variable to the target. |
| `child` | An arc points from the target to the variable. |
| `co-parent` | The variable and the target are both parents of the same variable. |
| `other` | No direct connection. |

A high MI with the relation `other` indicates that the variable is informative about the
target, and that the learned structure explains this through other variables.

!!! note "MI is not an effect estimate"

    Neither the MI nor the relation estimates the effect of a variable on the target. MI
    measures association in the fitted network, including indirect association.

??? info "Why MI given the parents of the target is not reported"

    In a Bayesian network, each variable is independent of its non-descendants given its
    parents. The MI given the parents of the target is therefore exactly zero for all
    variables except descendants of the target. It describes the model, not the data, and is
    not reported.
