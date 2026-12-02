<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/logo-dark.svg">
    <img src="docs/assets/logo.svg" alt="layerbn: layered Bayesian networks for cohort studies" width="520">
  </picture>
</p>

<p align="center">
  <a href="https://doi.org/10.5281/zenodo.17302710"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.17302710.svg" alt="DOI"></a>
  <a href="https://umcu.github.io/layerbn/"><img src="https://img.shields.io/badge/docs-umcu.github.io%2Flayerbn-2166ac" alt="Documentation"></a>
  <a href="https://github.com/umcu/layerbn/actions/workflows/ci.yml"><img src="https://github.com/umcu/layerbn/actions/workflows/ci.yml/badge.svg" alt="tests"></a>
  <img src="https://img.shields.io/badge/python-3.11%E2%80%933.14-blue" alt="Python 3.11 to 3.14">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licence-MIT-green" alt="MIT licence"></a>
</p>

**layerbn** learns a Bayesian network from cohort data within an order of the variables that
you specify. Variables are assigned to ordered layers, for example background, exposures,
baseline measures and outcome. An arc can only point to a variable in the same layer or a
later layer. layerbn reports which of the allowed arcs the data support, how stable each arc
is under bootstrap resampling, and how strongly each variable is associated with the outcome.

The study is described in a spreadsheet and a settings file. No programming is required.

<p align="center">
  <img src="docs/assets/example-network.png" alt="Example network: layers from background to outcome, each variable with its distribution" width="82%">
</p>

<sub>Network learned from the simulated example. Each row is a layer, in the assumed order
from top to bottom. Each card shows the distribution of a variable in the fitted network.
Darker and wider arcs are more stable and more informative. The percentage on an arc is the
proportion of bootstrap resamples in which the arc was learned.</sub>

**Documentation: [umcu.github.io/layerbn](https://umcu.github.io/layerbn/)**

---

## Requirements

- **Python 3.11, 3.12, 3.13 or 3.14** on Windows, macOS or Linux. Python 3.15 is not yet
  supported. Step 1 below shows how to check the version.
- The data in **one table**, with one row per participant, one column per variable and a
  header row, as a CSV, Excel, SPSS or Stata file. See [Preparing the data](#preparing-the-data).
- An **order of the variables**, based on which variables can influence which. layerbn does
  not estimate this order from the data.

Knowledge of Python is not required. You enter a few commands in a terminal and edit two
files. Running the example takes about 15 minutes.

## Quick start

### 1. Check the Python version

| macOS | Windows |
| --- | --- |
| Press <kbd>Cmd</kbd>+<kbd>Space</kbd>, type **Terminal** and press Enter. Enter `python3 --version`. | Press the Windows key, type **PowerShell** and press Enter. Enter `python --version`. |

The output must be `Python 3.11` to `Python 3.14`. Otherwise, install Python 3.14 from
[python.org/downloads](https://www.python.org/downloads/) (under *Looking for a specific
release?*). On Windows, select
**Add python.exe to PATH** on the first screen of the installer. Close the terminal and open
a new one.

> On macOS, the commands are `python3` and `pip3`; on Windows, `python` and `pip`. This README
> uses `python`. On macOS, use `python3` instead.

### 2. Install layerbn

| macOS | Windows |
| --- | --- |
| `python3 -m pip install "https://github.com/umcu/layerbn/archive/refs/heads/main.zip"` | `python -m pip install "https://github.com/umcu/layerbn/archive/refs/heads/main.zip"` |

Use `python3 -m pip`, not `pip`. On macOS, `pip` often belongs to an older Python version
than `python3`.

To verify the installation, enter:

```bash
layerbn --help
```

If the output is `command not found`, use `python3 -m layerbn` instead of `layerbn` for all
commands (on Windows, `python -m layerbn`). See [Common problems](#common-problems) to fix
this permanently.

### 3. Move to a working folder

The terminal has a working folder. Use `cd` (change directory) to move to the folder where
you want to store your analyses, for example Documents:

| macOS | Windows |
| --- | --- |
| `cd ~/Documents` | `cd $HOME\Documents` |

You can also type `cd ` followed by a space, drag the folder from Finder or Explorer into the
terminal window and press Enter. Enclose paths that contain spaces in quotes, for example
`cd "My analyses"`.

### 4. Create the example project

```bash
layerbn init my-study
```

This creates the folder `my-study`:

```
my-study/
├── settings.yml          analysis settings (text editor)
├── variables.xlsx        variables and layers (Excel)
└── data/
    └── demo_cohort.csv   simulated data, 800 participants
```

### 5. Run the analysis

```bash
cd my-study
layerbn run --fast
```

The run takes about 20 seconds. `--fast` uses fewer bootstrap resamples and is intended for
trial runs.

### 6. Open the report

The results are saved in `my-study/results/`. Open the report in a browser:

| macOS | Windows |
| --- | --- |
| `open results/report.html` | `start results\report.html` |

You can also double-click `report.html` in Finder or Explorer. The report contains all
figures and tables, a description of how to read each, and a draft methods paragraph. The
folder `results/networks/` contains an **interactive explorer** for each network.

## Analysing your own data

Create an empty project next to the example:

```bash
cd ..                          # move to the folder that contains my-study
layerbn init my-cohort --blank
cd my-cohort
```

| Step | Task | Tool |
| --- | --- | --- |
| 1 | **Prepare the data** as one table, using the checklist below. | statistical software |
| 2 | **Copy the data file** to the `data` folder of the project. | Finder or Explorer |
| 3 | **Enter the file name** in `settings.yml`, for example `file: data/my_cohort.csv`. | text editor |
| 4 | **Fill in `variables.xlsx`**: on the `layers` sheet, one row per layer, with the first layer at the top; on the `variables` sheet, one row per data column to include. The `instructions` sheet describes each column. | Excel |
| 5 | **Check the files** with `layerbn check --figure`. The command reads all files without fitting a model, reports any problems and draws the layers to `results/figures/design.png`. Repeat until the files are valid. | terminal |
| 6 | **Run the analysis** with `layerbn run --fast` for a trial run, then `layerbn run` for the final results. | terminal |

For a detailed description of each step, see the
[step-by-step guide](https://umcu.github.io/layerbn/guide/).

## Preparing the data

layerbn requires an analysis-ready table. Check the following before step 2:

- **One row per participant and one column per variable**, with the column names in the first
  row. Use short names without spaces, such as `AGE`, `SBP` or `SCORE_A`. Additional columns,
  such as an ID, are ignored.
- **Missing values are empty cells.** Codes such as `-99`, `999` or `.` are read as values;
  replace them with empty cells. For all variables or per variable, missing values can be
  modelled as a separate state `Missing` (`missing: category`), the participants concerned can
  be excluded (`missing: drop_rows`), or the values can be imputed beforehand. See
  [Missing values](https://umcu.github.io/layerbn/guide/missing/).
- **Categories are stored as text where possible**, for example `Female`/`Male` or
  `No`/`Yes`. Numeric codes are also accepted: a numeric column with at most 10 distinct
  values is treated as categorical.
- **Continuous variables are numbers** without units or text (`63.5`, not `63.5 yrs`). By
  default, they are divided into 4 groups of equal size. Cut-off values can be set per
  variable.
- **The outcome is a single column**, for example `No`/`Yes` for an event during follow-up.
  layerbn does not process dates or time-to-event data.
- **Sample size**: a few hundred participants for 15 to 20 variables. With fewer
  participants, use fewer variables.

CSV files saved by Excel with semicolons and decimal commas (Dutch or German regional
settings) are supported. Value labels in SPSS (`.sav`) files are used as category names.

## Documentation

| Page | Contents |
| --- | --- |
| [Install](https://umcu.github.io/layerbn/start/install/) | Python, the terminal and the installation of layerbn on Windows and macOS. |
| [Your own study](https://umcu.github.io/layerbn/guide/) | The six steps: data, layers, workbook, settings, check and run. |
| [Reading the results](https://umcu.github.io/layerbn/results/) | The meaning and limitations of each figure and table. |
| [Reference](https://umcu.github.io/layerbn/reference/) | All columns, settings, commands and functions. |
| [Error messages](https://umcu.github.io/layerbn/help/troubleshooting/) | Causes and solutions for each message. |

The network shows associations that the data support, in the assumed order. It does not
estimate causal effects.

## Common problems

<details>
<summary><code>ERROR: Package 'layerbn' requires a different Python: 3.9.6 not in '>=3.11'</code></summary>

The `pip` command belongs to an older Python installation, often the Python 3.9 included with
Apple's developer tools. Install with `python3 -m pip install ...` instead of `pip install ...`.
</details>

<details>
<summary><code>Failed to build scikit-learn</code>, or <code>requires a different Python: 3.15</code></summary>

layerbn does not yet support Python 3.15. Install Python 3.14 from
[python.org](https://www.python.org/downloads/) next to your current version, and install
layerbn with that version:

```bash
python3.14 -m pip install "https://github.com/umcu/layerbn/archive/refs/heads/main.zip"   # macOS
py -3.14 -m pip install "https://github.com/umcu/layerbn/archive/refs/heads/main.zip"     # Windows
```

Then use `python3.14 -m layerbn` (Windows: `py -3.14 -m layerbn`) if the `layerbn` command is
not found.
</details>

<details>
<summary><code>layerbn: command not found</code> (or "not recognized")</summary>

layerbn is installed, but the folder where pip installs commands is not on your PATH. The
installation output then warns that the script is installed in a folder that is not on PATH,
for example `~/Library/Python/3.14/bin`. Use `python3 -m layerbn` instead of `layerbn` (on
Windows, `python -m layerbn`), or add the folder to your PATH on macOS (replace `3.14` with
your Python version):

```bash
echo 'export PATH="$HOME/Library/Python/3.14/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```
</details>

<details>
<summary><code>error: externally-managed-environment</code> during installation</summary>

This Python installation, for example Homebrew Python on macOS, does not allow packages to be
installed directly. Create a virtual environment once, and activate it in each new terminal:

```bash
python3 -m venv ~/layerbn-env
source ~/layerbn-env/bin/activate          # Windows: $HOME\layerbn-env\Scripts\Activate.ps1
python -m pip install "https://github.com/umcu/layerbn/archive/refs/heads/main.zip"
```
</details>

<details>
<summary><code>can't open file '.../layerbn': [Errno 2] No such file or directory</code></summary>

The `-m` is missing. Use `python3 -m layerbn init my-study`, not `python3 layerbn init my-study`.
</details>

<details>
<summary><code>data file not found</code></summary>

The path in `data: file:` is relative to the folder that contains `settings.yml`. For a file
in the `data` folder of the project, enter `file: data/name.csv` with the exact file name,
including the extension. You can also use a full path.
</details>

<details>
<summary><code>N variable(s) in the design table are not columns of the data file</code></summary>

The values in the `variable` column of `variables.xlsx` must match the column names in the
data exactly, including upper and lower case. The message suggests the most similar column
name.
</details>

<details>
<summary><code>The data has missing values</code></summary>

Set `missing: category` in `settings.yml` to model missing values as a state `Missing`, or
`missing: drop_rows` to exclude the participants concerned. You can also set the option per
variable in the `missing` column of `variables.xlsx`. The message lists the number of missing
values per variable.
</details>

For other messages, see [Error messages](https://umcu.github.io/layerbn/help/troubleshooting/).

## Development

```bash
git clone https://github.com/umcu/layerbn
cd layerbn
pip install -e ".[dev,notebook,docs]"

pytest                  # test suite, about one minute
ruff check layerbn tests
mkdocs serve            # documentation at http://127.0.0.1:8000
```

## Citation and licence

layerbn is released under the [MIT licence](LICENSE). Citation metadata are in
[CITATION.cff](CITATION.cff); see [Citing layerbn](https://umcu.github.io/layerbn/about/citing/).
Versions up to 1.2.1 were released as `vcibayes`. The Zenodo concept DOI refers to all
versions under both names.

Developed by the [Vascular Cognitive Impairment (VCI) research group](https://research.umcutrecht.nl/research-groups/vascular-cognitive-impairment-vci/)
at UMC Utrecht, department of Neurology and Neurosurgery. This project was led by
[Malin Overmars, PhD](https://research.umcutrecht.nl/researchers/malin-overmars/).
Networks are fitted with [pyAgrum](https://pyagrum.gitlab.io/).
