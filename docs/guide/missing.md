# Missing values

Most cohorts have empty cells. layerbn offers three ways to deal with them, and you can choose
**per variable**.

| Choice | What happens | Use it when |
| --- | --- | --- |
| `error` (default) | The check stops and lists how many values are missing in which variable. | You want to decide consciously, variable by variable. |
| `category` | The empty cells become a state of their own, **`Missing`**, which the network models like any other value. Nobody is dropped. | Being missing can itself **mean something**: a test not done because the person was too ill, a questionnaire not returned, a measurement skipped for a clinical reason. |
| `drop_rows` | Participants without a value for this variable are left out. | Values are missing for reasons unrelated to the study (a lost form, a broken device), and only a few are missing. |

Filling in values beforehand (imputation) is a fourth option, done in your own software
before layerbn sees the data.

## How to choose

=== "For every variable"

    In `settings.yml`:

    ```yaml
    data:
      missing: category
    ```

=== "Per variable"

    In `variables.xlsx`, sheet `variables`, use the column `missing` (a dropdown). An empty
    cell uses the setting above.

    | variable | layer | missing |
    | --- | --- | --- |
    | AGE | Background | |
    | SMOKING | Lifestyle | drop_rows |
    | MMSE | Clinical | category |
    | GAIT_SPEED | Clinical | category |
    | EVENT | Outcome | |

    Here, participants without smoking status are left out; a missing MMSE or gait speed is
    kept as `Missing`; and any missing age or outcome stops the check with a message, so you
    notice it.

## What it looks like

A variable with missing values kept as a category gets one more state, drawn last, in grey
and in italics. A continuous variable is cut into groups from the values that are there, and
`Missing` is added after them.

<figure markdown>
![A network with Missing states](../assets/example-missing.png)
<figcaption>The example with missing values in Exposure B (8%) and Measure 3 (15%). Measure 3 is
more often missing for people with the outcome, and the network keeps that information: the
arc from Measure 3 to the outcome carries the difference between measured and missing.</figcaption>
</figure>

`Missing` is a state like any other everywhere in the results:

- In the **report**, the bins table lists it after the groups, and the run notes how many values
  were missing in which variable.
- In a **profile** or **sweep** you can use it as a value: `MMSE: Missing` gives the
  probability of the outcome for people whose MMSE was not measured.
- In the **explorer** you can click it as evidence.

## Reading it

!!! warning "What an arc into or from `Missing` means"

    An arc to or from a variable with a `Missing` state may be carried by the missingness, by
    the measured values, or by both. Look at the card or the explorer: if the outcome differs
    mainly between *measured* and *missing*, the finding is about **who was measured**, not
    about the value of the measurement. Report it that way.

- `category` assumes nothing about **why** values are missing; it lets the data show whether
  being missing is related to other variables. That is its strength over dropping rows.
- A `Missing` state with very few participants (say, under 20) is poorly estimated, like any
  small group. Consider `drop_rows` for that variable instead.
- With `drop_rows`, the remaining participants may differ from the ones you left out. The run
  says how many were removed; report it.

[Back to the six steps :material-arrow-right:](index.md){ .md-button }
