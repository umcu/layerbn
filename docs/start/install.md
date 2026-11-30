# Install

Installation takes about five minutes and only needs to be done once.

## 1. Check the Python version

Open a terminal (see [Terminal basics](terminal.md)) and enter:

=== "macOS"

    ```bash
    python3 --version
    ```

=== "Windows"

    ```powershell
    python --version
    ```

layerbn requires Python 3.11 or later. If the output is `Python 3.11.x` or higher, continue
with step 2.

??? failure "Python is not found or the version is older than 3.11"

    Download and install Python from [python.org/downloads](https://www.python.org/downloads/).

    - **Windows**: on the first screen of the installer, select **Add python.exe to PATH**.
      Otherwise the terminal cannot find Python.
    - **macOS**: after the installation, open the Python folder in Applications and
      double-click *Install Certificates*.

    Close the terminal, open a new one and check the version again.

!!! note "`python` or `python3`"

    On macOS the commands are usually `python3` and `pip3`; on Windows they are `python` and
    `pip`. This documentation uses `python`. On macOS, use `python3` instead.

## 2. Install layerbn

```bash
python -m pip install "https://github.com/umcu/layerbn/archive/refs/heads/main.zip"
```

This installs layerbn and its dependencies, which takes one to two minutes. Git and a
GitHub account are not required.

## 3. Verify the installation

```bash
layerbn --help
```

The output lists the commands `init`, `check`, `run` and `migrate`.

??? failure "`layerbn: command not found` or `not recognized`"

    layerbn is installed, but the folder where pip places commands is not on your PATH.
    Use `python -m layerbn` instead of `layerbn` (on macOS, `python3 -m layerbn`). This works
    for every command in this documentation.

??? failure "`error: externally-managed-environment`"

    Some Python installations, such as Homebrew Python on macOS and the system Python on
    Linux, do not allow packages to be installed directly. Create a virtual environment for
    layerbn:

    === "macOS / Linux"

        ```bash
        python3 -m venv ~/layerbn-env
        source ~/layerbn-env/bin/activate
        python -m pip install "https://github.com/umcu/layerbn/archive/refs/heads/main.zip"
        ```

    === "Windows"

        ```powershell
        python -m venv $HOME\layerbn-env
        $HOME\layerbn-env\Scripts\Activate.ps1
        python -m pip install "https://github.com/umcu/layerbn/archive/refs/heads/main.zip"
        ```

        If PowerShell does not allow the activation script to run, enter the following
        command once and try again:
        `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`

    The prompt now starts with `(layerbn-env)`. Run the `activate` command again in each new
    terminal before you use layerbn.

??? failure "Errors about permissions, a proxy or SSL certificates"

    Installation can be restricted on computers managed by a hospital or university. Add
    `--user` to the install command. If the error persists, ask your IT department for
    permission to install Python packages from PyPI and GitHub, or use a virtual environment
    as described above.

## Optional packages

| Purpose | Command |
| --- | --- |
| Read Parquet files | `python -m pip install pyarrow` |
| Read SPSS (`.sav`) files | `python -m pip install pyreadstat` |
| Use the Jupyter notebook | `python -m pip install jupyterlab` |

CSV, Excel and Stata files do not require additional packages.

## Updating

To update layerbn, run the install command with `--upgrade`:

```bash
python -m pip install --upgrade "https://github.com/umcu/layerbn/archive/refs/heads/main.zip"
```

!!! info "Installing a specific version"

    The command above installs the latest version. To install a released version, replace
    `heads/main` with `tags/` followed by the version, for example `tags/v3.0.0`. Report the
    version in your publication. It is listed at the end of each report.

[Next: your first run :material-arrow-right:](first-run.md){ .md-button .md-button--primary }
