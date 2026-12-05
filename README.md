# Mapping the Computer Science Research Landscape

**COSC 3337 Data Science I, Fall 2026: Group Project**

**Team:** Usmaan Sayed (UH ID 2369979) and Jonathan Robin (UH ID 2365231)

We use the DBLP citation dataset (v10) to study papers from 16 computer science venues published from 2000 to 2016. The project covers four tasks: exploratory data analysis, clustering, regular classification and temporal classification.

## What's in the zip

| File | Contents |
|---|---|
| Report (PDF) | Our write-up, with all the figures and tables |
| `README.md` | This file |
| `01_preprocessing.ipynb` | Loads and cleans the raw data, picks the venues and years, and builds the TF-IDF features |
| `02_eda.ipynb` | Task 1: Exploratory data analysis |
| `03_clustering.ipynb` | Task 2: Clustering of venues, papers and authors |
| `04_classification.ipynb` | Task 3: Regular classification of papers and authors into venues |
| `05_temporal_classification.ipynb` | Task 4: Temporal classification (train on older papers, test on newer ones) |

The DBLP dataset is **not** included because it's too large. The `outputs/` and `figures/` folders aren't included either: the notebooks create them when they run.

## How to run

**1. Get the data.** Download `dblp.v10.zip` from the "Download Dataset" link on the course's *Group Project Data* page, then unzip it. Put the four JSON files in a folder called `data` next to the notebooks:

```
project folder/
├── data/
│   ├── dblp-ref-0.json
│   ├── dblp-ref-1.json
│   ├── dblp-ref-2.json
│   └── dblp-ref-3.json
├── 01_preprocessing.ipynb
├── 02_eda.ipynb
├── 03_clustering.ipynb
├── 04_classification.ipynb
└── 05_temporal_classification.ipynb
```

**2. Install the packages.** You need Python 3.12 or newer. We used Python 3.14.

```
pip install numpy pandas scipy scikit-learn matplotlib notebook
```

**3. Run the notebooks in order (01 to 05).** Open each one in Jupyter or VS Code and use *Restart & Run All*. Let each notebook finish before you start the next, because later notebooks read files that earlier ones save:

| Order | Notebook | Needs | Approx. time |
|---|---|---|---|
| 1 | `01_preprocessing.ipynb` | `data/` | 4 min |
| 2 | `02_eda.ipynb` | 01 | 2 min |
| 3 | `03_clustering.ipynb` | 01 | 2 mins |
| 4 | `04_classification.ipynb` | 01 | 25 to 40 min |
| 5 | `05_temporal_classification.ipynb` | 01 and 04 | 35 min |

## Where the results are

- **Inside each notebook:** every table and plot appears under the code that makes it.
- **`figures/`:** every chart as a PNG. The file name prefix shows which notebook made it: `eda_` (02), `clu_` (03), `clf_` (04) and `temp_` (05).
- **`outputs/`:** intermediate data files (cleaned papers, TF-IDF features, result tables) that the notebooks pass to each other.

Every random step uses `random_state = 42`, so the results should match our report. Only the training times will differ from one computer to another.

## Common problems

- **Memory:** notebook 01 reads about 4 GB of JSON, so a machine with at least 8 GB of RAM is recommended.
