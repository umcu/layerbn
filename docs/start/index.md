# Start here

This section explains how to install layerbn and run the example study on simulated data.
It takes about fifteen minutes. No programming experience is required: you enter a few
commands in a terminal and open the report in a browser.

<div class="grid cards" markdown>

-   :material-console:{ .lg } **1 · Terminal basics**

    How to open a terminal, check the current folder and move to another folder.

    [Terminal basics](terminal.md)

-   :material-download:{ .lg } **2 · Install**

    Check the Python version, install layerbn and solve common installation problems.

    [Install layerbn](install.md)

-   :material-play-circle-outline:{ .lg } **3 · Your first run**

    Create the example study, run it, and open the report and the interactive explorer.

    [Run the example](first-run.md)

</div>

To analyse your own data afterwards, see [Your own study](../guide/index.md).

!!! tip "Quick start"

    If you already use a terminal:

    ```bash
    python -m pip install "https://github.com/umcu/layerbn/archive/refs/heads/main.zip"
    layerbn init my-study && cd my-study
    layerbn run --fast
    open results/report.html        # Windows: start results\report.html
    ```
