# Reproducing the tAge figures

This repository contains the analysis notebook for *Transcriptomic aging clocks capture dynamic and partially reversible responses to radiation in human cancer*. The notebook uses the sample-level tAge scores and annotations in Supplementary Data 2 to reproduce Figures 1–7 and Supplementary Figures S1–S5. The cell-line DNA damage and damage-response contrasts used for Supplementary Figures S3–S5 are included in the notebook.

## Input files

Put `Supplementary_Data_2_npjAging.xlsx`, `tAge_reproduce_figures.ipynb`, and `requirements.txt` in the same folder. If the workbook is distributed separately, download Supplementary Data 2 from the article and use the exact filename above. The notebook reads the workbook sheets directly. The workbook supplies the tAge scores needed for this analysis.

## Set up the environment

Use Python 3.12 and run these commands from the folder containing the three files. The commands install all dependencies and register the `Python (tAge)` kernel in the same virtual environment.

**macOS or Linux**

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m ipykernel install --sys-prefix --name tage --display-name "Python (tAge)"
```

**Windows (PowerShell)**

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m ipykernel install --sys-prefix --name tage --display-name "Python (tAge)"
```

## Run the notebook

Start JupyterLab from the same folder. On macOS or Linux, run `python -m jupyterlab` with the environment active. In Windows PowerShell, run `.\.venv\Scripts\python.exe -m jupyterlab`. Open `tAge_reproduce_figures.ipynb`, select the **Python (tAge)** kernel, and choose **Run → Run All Cells**.

To execute all cells from the command line on macOS or Linux, run the command below with the environment active. In Windows PowerShell, use `.\.venv\Scripts\python.exe` in place of `python`.

```bash
python -m nbconvert --to notebook --execute --ExecutePreprocessor.kernel_name=tage --ExecutePreprocessor.timeout=600 --output-dir=reproduced_figures --output=tAge_reproduce_figures.executed tAge_reproduce_figures.ipynb
```

## Outputs

The notebook writes the results to `reproduced_figures/`.

- `F1.pdf` through `F7.pdf` are the seven main figures.
- `S1.pdf` through `S5.pdf` are the five supplementary figures.
- `panels/` contains the intermediate PDF panels.
- `statistics_log.csv`, `tcga_paired.csv`, `tcga_age.csv`, `ddr_statistics.csv`, and `ddr_line_deltas.csv` contain the supporting results.

The command-line run also saves an executed copy of the notebook in the output folder.
