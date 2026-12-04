# Mapping the Computer Science Research Landscape

**COSC 3337 Data Science I, Fall 2026: Group Project**

**Team:** Usmaan Sayed (UH ID 2369979) and Jonathan Robin (UH ID 2365231)

This project uses the DBLP citation dataset (version 10) to study papers published at 16 well-known computer science venues from 2000 to 2016. It covers four tasks: exploratory data analysis, clustering, regular classification and temporal classification.

This README explains how to go from our zip file to running the notebooks and getting the figures and results in our report.

---

## What's in the zip

| File | What it is |
|---|---|
| The report (PDF) | Our write-up of the results |
| `README.md` | This file |
| `requirements.txt` | The Python packages to install (step 3) |
| `01_preprocessing.ipynb` | Loads and cleans the raw data, picks the venues and years, and builds the features the other notebooks use |
| `02_eda.ipynb` | Task 1: Exploratory data analysis |
| `03_clustering.ipynb` | Task 2: Clustering |
| `04_classification.ipynb` | Task 3: Regular classification |
| `05_temporal_classification.ipynb` | Task 4: Temporal classification |

**Not included:** the DBLP dataset, which is too large (step 2 shows where to get it), and the `outputs/` and `figures/` folders, which the notebooks create when they run.

---

## Quick start

If you've set up Python projects before, this is all you need:

1. Unzip our submission into a new folder.
2. Download the DBLP v10 data and put its four JSON files in a `data` folder inside it.
3. Create a virtual environment and run `pip install -r requirements.txt`.
4. Run the notebooks in order, 01 to 05, each with *Restart & Run All*.

The steps below explain each one in detail.

---

## Step 1: Unzip the submission

Unzip our zip file into a new, empty folder, for example `C:\COSC3337` on Windows or `~/COSC3337` on macOS/Linux. We call this the **project folder**. Run every command in this README from inside it:

```powershell
cd C:\COSC3337
```

On Windows, a short path like `C:\COSC3337` is safest, because Windows limits file paths to 260 characters, which can break the Jupyter install in step 5.

## Step 2: Download the data

You'll need about 8 GB of free disk space in total: about 2 GB for the download, 4 GB for the unzipped data and 1 GB for the files the notebooks save.

1. Download **`dblp.v10.zip`** (about 2 GB) from the "Download Dataset" link on the course's *Group Project Data* page. This is the DBLP citation network, version 10, from AMiner: 3,079,007 papers up to October 2017.
2. Unzip it. You get a folder called `dblp-ref` with four files, `dblp-ref-0.json` to `dblp-ref-3.json`.
3. Rename the `dblp-ref` folder to **`data`** and move it into the project folder.

The project folder should now look like this:

```
COSC3337/
├── data/
│   ├── dblp-ref-0.json
│   ├── dblp-ref-1.json
│   ├── dblp-ref-2.json
│   └── dblp-ref-3.json
├── 01_preprocessing.ipynb
├── 02_eda.ipynb
├── 03_clustering.ipynb
├── 04_classification.ipynb
├── 05_temporal_classification.ipynb
├── README.md
├── requirements.txt
└── the report (PDF)
```

The JSON files must be directly inside `data/`, not in `data/dblp-ref/`.

## Step 3: Set up Python and install the packages

You need **Python 3.12 or newer**. We used Python 3.14.0. You can check your version with `python --version` (or `python3 --version` on macOS/Linux).

Next, create a virtual environment called `.venv` in the project folder and install the packages listed in `requirements.txt`.

**Windows** (PowerShell or Command Prompt):

```powershell
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
```

**macOS / Linux:**

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

This installs the exact versions we used: numpy 2.5.5, pandas 3.1.2, scipy 1.18.1, scikit-learn 1.9.1 and matplotlib 3.11.2. It also installs ipykernel 7.4.0, which lets VS Code and Jupyter run the notebooks with this environment.

- These commands use the environment's own Python directly, so you don't need to activate it.
- On Windows, if `python` isn't recognized, use `py` instead (for example `py -m venv .venv`).

## Step 4: Check the setup

Run this from the project folder. On macOS/Linux, start it with `.venv/bin/python` instead of `.venv\Scripts\python.exe`.

```powershell
.venv\Scripts\python.exe -c "import os, numpy, pandas, scipy, sklearn, matplotlib; print('packages OK'); print('data files found:', sum(os.path.exists(f'data/dblp-ref-{i}.json') for i in range(4)), 'of 4')"
```

You should see:

```
packages OK
data files found: 4 of 4
```

- If it finds fewer than 4 data files, go back to step 2.
- If you get a `ModuleNotFoundError`, go back to step 3.

## Step 5: Open the notebooks

Use either VS Code or Jupyter in the browser.

**Option A: VS Code** (with the Python and Jupyter extensions installed)

1. Open the project folder (*File → Open Folder*).
2. Open a notebook and click **Select Kernel** in the top-right corner.
3. Choose *Python Environments*, then `.venv`.

**Option B: Jupyter Notebook in the browser**

Install Jupyter into the same environment and start it from the project folder.

Windows:

```powershell
.venv\Scripts\python.exe -m pip install notebook
.venv\Scripts\python.exe -m notebook
```

macOS / Linux:

```bash
.venv/bin/python -m pip install notebook
.venv/bin/python -m notebook
```

A browser tab opens showing the project folder. Use the default *Python 3 (ipykernel)* kernel, which runs the `.venv` Python.

## Step 6: Run the notebooks in order

Run each notebook from top to bottom with a fresh kernel:

- **VS Code:** click **Restart**, then **Run All**.
- **Jupyter:** *Kernel → Restart Kernel and Run All Cells*.

Run them **in this order**, and let each one finish before starting the next. The later notebooks read files that the earlier ones save.

| Order | Notebook | Needs files from | Time on our laptop |
|---|---|---|---|
| 1 | `01_preprocessing.ipynb` | `data/` (step 2) | about 4 min |
| 2 | `02_eda.ipynb` | 01 | about 2 min |
| 3 | `03_clustering.ipynb` | 01 | **(to fill in)** |
| 4 | `04_classification.ipynb` | 01 | 25 to 40 min |
| 5 | `05_temporal_classification.ipynb` | 01 and 04 | about 35 min |



## Step 7: Find the results

- **In the notebooks:** each result is printed or plotted right under the code that makes it, and most come with a short "What we see" note. Each notebook ends with a **Summary (for the report)** section that collects its main numbers.
- **In `figures/`:** every chart as a PNG file, plus a few small CSV tables. The file names start with the notebook they come from, for example `eda_` (02), `clf_` (04) and `temp_` (05).
- **In `outputs/`:** data files the notebooks pass to each other, such as the cleaned papers, the TF-IDF features and result tables. You don't need to open these.

Every random step (splits, samples and models) uses `random_state = 42`, so your results should match the ones in the notebooks and the report. Only the training times printed in 04 and 05 will be different on another computer.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `FileNotFoundError: data/dblp-ref-0.json` | The data isn't in the right place. See step 2. |
| `FileNotFoundError: outputs/...` | An earlier notebook hasn't been run yet. Run 01 first, and 04 before 05. |
| `ModuleNotFoundError: No module named ...` | The notebook isn't using the `.venv` kernel. Select it (step 5) and restart the kernel. |
| `python` is not recognized (Windows) | Use `py` instead of `python`, or install Python from python.org. |
| The Jupyter install fails with a long-path error (Windows) | Move the project folder to a short path such as `C:\COSC3337`, delete the `.venv` folder, and repeat steps 3 to 5. |
