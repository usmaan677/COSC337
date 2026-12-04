# CLAUDE.md: COSC 3337 DBLP Group Project

This file gives an assistant (or a teammate) all the context for this project: the goals, the rules, what's been built, the decisions made and why, and what's left to do. Read it all before writing code.

## Team and deadlines
- **Team:** Usmaan Sayed (2369979) and Jonathan Robin (2365231). Names and UH IDs must appear in the README, the report, and the top of every notebook.
- **Course:** COSC 3337 Data Science I, Fall 2026 (Instructor: Jingchao Ni).
- **Final submission is due Dec 4, 2026.** It's one zip containing **only**:
  1. a PDF report (5 to 10 pages, with the figures and tables in it),
  2. all the Python notebooks (required),
  3. a README (Markdown).
- **Never include** the DBLP dataset or the intermediate files (`outputs/`, `figures/`) in the zip. The README says where to put the data, and the notebooks regenerate everything else.
- **Don't include this CLAUDE.md** or `preprocessing_explained.md` in the zip either.
- The grader **runs the notebooks** to reproduce every figure and result, so each notebook must work with Restart & Run All, in order.

## The proposal (already submitted, it's our plan)
Title: *Mapping the Computer Science Research Landscape*. We picked 4 of the 5 tasks:

| Task | Owner |
|---|---|
| 1. Exploratory Data Analysis | Usmaan |
| 2. Clustering (venues, papers, **and** authors) | Usmaan |
| 3. Regular Classification (papers and authors into venues) | **Jonathan** |
| 4. Temporal Classification (train on 2000 to 2010, test on 2011 to 2016) | **Jonathan** |

We skipped Anomaly Detection. From the proposal:
- **Task 3:** compare Naive Bayes, linear SVM, Decision Tree and Random Forest. Use a stratified split and cross-validation. Evaluate with accuracy, macro-F1 and confusion matrices, and look at misclassified papers.
- **Task 4:** train on 2000 to 2010 and test on 2011 to 2016, using the same venues and models as Task 3 so the results can be compared. See whether some venues get harder to predict as topics change, and compare keywords across the two periods.
- Cross-task idea: if clustering shows two venues overlap, check whether the classifiers confuse them too.

The brief says it's fine to adjust methods from the proposal in the final report.

## Grading (from the brief), so aim for these
- **Comprehensiveness and depth** of the analysis.
- For clustering and classification, **compare multiple models with different parameter settings** to justify the best one. Don't just pick one model.
- Choosing challenging tasks, and **explaining why they're challenging**, beats easy tasks without a justification.
- **In-depth analysis and well-supported conclusions** beat simply reporting numbers.
- **Case studies:** for each task, look at a few example papers, authors or venues and explain the predicted class or cluster using their keywords.
- Correct code, and a clear, readable report.

### What the brief suggests for our tasks
- **Regular classification:**
  - Use venues as the class labels. Classify **papers and authors** using TF-IDF features.
  - Compare classifiers with **accuracy, macro-F1 and micro-F1**, and compare **training time** (efficiency).
  - Decision Tree, Random Forest and LGBM can output the **most predictive features (keywords)**. Find the most predictive keywords **per class** and discuss what they mean.
- **Temporal classification:**
  - Split by a year threshold, so older papers train and newer papers test. Classify **authors and papers**.
  - **Test different year thresholds.** Compare classifiers' performance and efficiency, find the most predictive features per class, and discuss what that means.

## Hard rules from Usmaan
1. **Only use methods taught in class (lectures L1 to L18). Nothing advanced or extra.** That means no GNNs, no neural networks, no UMAP, no topic models.
   - Classifiers taught: KNN, Naive Bayes, Decision Tree, SVM (linear and RBF kernel), and the ensembles Bagging, Random Forest, AdaBoost and LGBM.
   - Evaluation taught: accuracy, precision/recall/F1 (macro and micro), confusion matrix, stratified sampling, cross-validation.
   - Preprocessing taught: TF-IDF, z-score and min-max normalization, PCA, sampling.
   - Clustering taught: K-Means, hierarchical/agglomerative, DBSCAN, SSE, silhouette.
2. **Keep the code as simple as possible.**
   - Write it like a student would: plain loops, simple pandas, short helper functions with comments.
   - No clever one-liners and no heavy abstractions.
   - Use a markdown cell before each step explaining what it does and why.
   - Leave "What we see: ___" boxes for interpretation. The person writes those from the real results.
3. **Don't claim things the data doesn't show.** Say "most likely" when it's a guess.
4. Every number in the report must come from a code cell.

## Folder layout (local)
```
project/
├── data/                 dblp-ref-0.json ... dblp-ref-3.json   (not in zip)
├── outputs/              made by 01_preprocessing.ipynb        (not in zip)
├── figures/              made by each notebook                 (not in zip)
├── 01_preprocessing.ipynb   done (Usmaan)
├── 02_eda.ipynb             done, run on real data; write-up in progress (Usmaan)
├── 03_clustering.ipynb      to do (Usmaan)
├── 04_classification.ipynb  to do (Jonathan)
├── 05_temporal_classification.ipynb   to do (Jonathan)
└── README.md
```

## What `01_preprocessing.ipynb` does (finished, run on the real data)
1. **Loads** all 4 JSON files line by line: 3,079,007 papers. The first pass keeps metadata only (no abstract text) to save memory.
2. **Checks data quality:**
   - 16.5% of papers have no venue and 17.2% have no abstract.
   - There are 0 duplicate ids, and 13,269 duplicate titles across the whole dataset.
   - **n_citation = 50 appears 852,684 times** (more often than 0 or 1), so it's treated as a placeholder. The column `citations_known` is the citation count with 50 set to NaN. **Use `citations_known` for anything about citations.**
3. **Standardizes venue names:** lowercase, `&` becomes "and", punctuation removed, spaces collapsed. This took 5,079 names down to 4,877.
4. **Removes noisy papers:** no title, no venue, no authors, no year, arXiv/CoRR venues, and duplicate ids. 2,523,745 papers remain.
   - Removing arXiv follows the instructor's own example on the "Group Project Data" slides. CoRR is DBLP's name for arXiv.
5. **Picks the years and venues:**
   - Years are 2000 to 2016. 2017 is incomplete because the data ends in October 2017.
   - The 16 venues come from 13 research areas: a hand-picked list of well-known venues, each required to pass these data checks:
     - at least 1,000 papers in 2000 to 2016, **and**
     - at least 200 papers in **both** 2000 to 2010 and 2011 to 2016, so temporal classification has data in both periods.
   - `MAX_VENUES = 16`, so STOC (Theory) isn't cut off.

| Short name | Area | Short name | Area |
|---|---|---|---|
| ICML | Machine Learning | CHI | HCI |
| NeurIPS | Machine Learning | SIGIR | Information Retrieval |
| KDD | Data Mining | WWW | Web |
| SIGMOD | Databases | ICRA | Robotics |
| VLDB | Databases | INFOCOM | Networking |
| CVPR | Computer Vision | ICSE | Software Engineering |
| ICCV | Computer Vision | CCS | Security |
| ACL | NLP | STOC | Theory |

6. **Loads the abstracts** for the selected papers and drops papers with no abstract. That leaves **75,281 papers**. `text` = title + " " + abstract. `period` = "train (2000-2010)" or "test (2011-2016)".
7. **Builds the author table:** authors with at least 5 papers in our venues, which gives **11,041 authors** (out of 95,254). Each has `main_venue` (the venue they publish in most), which is **the class label for author classification**, plus `paper_ids`.
8. **Builds the TF-IDF features:**
   - The vectorizer is `TfidfVectorizer(stop_words=my_stop_words, max_features=1000)` on `text`.
   - `my_stop_words` is sklearn's `ENGLISH_STOP_WORDS` plus `EXTRA_STOP_WORDS`, a list of academic filler words like propose, novel, based and using. The full list is in the notebook. **Reuse the exact same list** in the temporal notebook.
   - Venue and author features are the **average** of their papers' TF-IDF rows.

### Output files (in `outputs/`) and how to load them
```python
import pandas as pd, numpy as np
from scipy import sparse

papers  = pd.read_pickle("outputs/selected_papers.pkl")     # 75,281 rows
authors = pd.read_pickle("outputs/selected_authors.pkl")    # 11,041 rows
venues  = pd.read_csv("outputs/selected_venues.csv")        # columns: venue, short, area (16 rows)
X_papers  = sparse.load_npz("outputs/tfidf_papers.npz")     # rows in the SAME ORDER as papers
X_authors = np.load("outputs/tfidf_authors.npy")            # rows in the SAME ORDER as authors
X_venues  = np.load("outputs/tfidf_venues.npy")             # rows in the SAME ORDER as venues
words     = pd.read_csv("outputs/tfidf_words.csv")["word"].values   # the 1000 column names
```
- Useful paper columns: `id, title, abstract, text, authors` (a "A|B|C" string), `venue` (full cleaned name), `venue_short` (e.g. "ICML"), `area, year, period, n_citation, citations_known, n_references, n_authors`.
- Useful author columns: `author, n_papers, n_venues, main_venue` (full name, which maps to short through `venues`), `first_year, last_year, total_citations, paper_ids`.
- `papers_meta.pkl` holds **all** 2.5M cleaned papers (metadata and titles, no abstracts), used by EDA and venue clustering.
- `preprocessing_log.csv` holds the papers left after each step (for the report).

## Known data issues (use them in the report, and keep them in mind)
- **The citation count 50 is a placeholder.** Use `citations_known`.
- **Some venue-years are missing or small:**
  - CVPR 2002 and CCS 2000 have 0 papers.
  - ICRA and INFOCOM 2014 are about half their usual size, and ACL 2015 has only 88 papers.
  - ICCV is held in odd years, so its even years are much smaller.
  - These are most likely gaps in the dataset, not real drops.
- **The classes are imbalanced.** ICRA (12,711 papers) and CHI (10,358) are about 10x bigger than STOC (1,116) and CCS (1,921). So use stratified splits, report **macro-F1** (not only accuracy), and consider sampling an equal number per venue. The instructor's slide example sampled 3,000 papers from each of 6 venues.
- **Author name ambiguity.** Common names like "Wei Wang" and "Lei Zhang" publish in 15 of our 16 venues, which is most likely several people merged. This is a limitation, and it adds noise to author classification.
- **Duplicate titles.** 22 selected papers share a title (11 pairs). 7 pairs are the same work at two venues, 2 are recurring workshop titles, and 2 are true duplicate entries. They were left in, since there are too few to matter.
- **Related venues share vocabulary:** CVPR and ICCV, ICML and NeurIPS, SIGMOD and VLDB (and SIGIR and WWW nearby). Expect classifiers to confuse these pairs. That's a good thing to analyze, not a bug.

## EDA findings so far (from `02_eda.ipynb` on the real data)
- **The data is skewed.** Citations have a mean of 28.7 and a median of 4. The median author has 1 paper (51% have only one).
- **Growth from 2000–05 to 2011–16:**
  - Fastest: CCS 7.4x, ICCV 3.8x, ICML 3.3x, CHI 3.2x.
  - Flat: STOC 1.1x and ICRA 1.1x.
- **Keyword trend:** "deep" and "neural" stay under 2% of papers until about 2013, then reach 7–9% by 2016, and "learning" rises to 20%. **This is the main reason temporal classification should be harder:** test-period papers use words that barely existed in training.
- **Top words per venue are clear and distinct.** For example:
  - CVPR: image, object, recognition
  - SIGMOD: query, database
  - ICRA: robot, motion
  - STOC: polynomial, approximation
- **The most-cited paper is AlexNet** (NeurIPS 2012, 22,884 citations). Its words (deep, neural, network) don't match NeurIPS's usual top words, which makes it a good case-study candidate for temporal classification.
- **In the PCA venue plot,** CVPR sits with ICCV, ICML with NeurIPS, and SIGMOD/VLDB/SIGIR together. Two PCA components explain only about 2% of the variance.

## Jonathan's tasks: plan and tips

### `04_classification.ipynb` (Task 3: Regular Classification)
1. **Load** the files above. The features for papers are `X_papers` and the labels are `papers["venue_short"]`. For authors, the features are `X_authors` and the labels are the main venue mapped to its short name.
2. **Split:** a stratified 70/30 train/test split with `random_state=42`. Because of the imbalance, also try (or use) a **balanced sample** (the same number of papers per venue, capped by the smallest venue's size), and say which one you used and why.
3. **Models** (from the proposal, all taught): Multinomial Naive Bayes, Linear SVM (`LinearSVC`), Decision Tree and Random Forest. Optionally add KNN and AdaBoost/LGBM for a fuller comparison.
4. **Tune a few settings per model with cross-validation,** so the choice of best model is justified, which the rubric rewards. For example:
   - Decision Tree: `max_depth`
   - Random Forest: `n_estimators`
   - SVM: `C`
   - KNN: `k`
5. **Report** accuracy, macro-F1, micro-F1 and **training time** in one comparison table, plus a **confusion matrix** for the best model.
6. **Predictive keywords per class:** Random Forest's `feature_importances_` gives the most important words overall. For words **per venue**, Naive Bayes' `feature_log_prob_` (one row per class) is simple and taught.
7. **Case studies:** take 2 or 3 misclassified papers (e.g. an ICML paper predicted as NeurIPS) and explain the mistake using their top keywords. Also do one author.
8. Do the same for **authors** (fewer rows, so it's faster). Discuss whether authors are easier or harder to classify than papers, and why (name ambiguity, people who publish in several venues).

### `05_temporal_classification.ipynb` (Task 4: Temporal Classification)
1. **Fit a new TF-IDF on training-year papers only,** with the same `my_stop_words` and `max_features=1000`, then `transform` the test papers. Don't reuse `tfidf_papers.npz` here. It was fit on all years, which would leak test-period vocabulary into training.
2. **Main split:** train on 2000 to 2010 and test on 2011 to 2016. **Also try other thresholds,** because the brief asks for different thresholds. For example 2006, 2008, 2010 and 2012: train on papers up to the threshold and test on papers after it. Make a line chart of macro-F1 against the threshold for each model.
3. **Use the same models and settings as Task 3,** and compare against Task 3's random-split scores. The drop in performance is the key result.
4. **Look at which venues get worse in the confusion matrix** and link that to the keyword changes. The EDA "top words per period" table and the keyword-trend chart are evidence.
5. Find the **predictive keywords per venue in the training period**, and compare them with the test period's top words.
6. **Authors:** for each author, build a profile from their 2000–2010 papers to train on, and a profile from their 2011–2016 papers to test on. Use the main venue in each period as the label. Or keep it to papers only and say why. Keep it simple.
7. **Case study:** a 2011–2016 paper using new words (e.g. "deep", "neural") that gets misclassified, such as AlexNet.

## Report plan (5 to 10 pages)
About 0.5 page for the intro and data, 1 page for preprocessing (the step-count table and the data issues), 2 pages for EDA (4 or 5 key figures), 2.5 pages for clustering, 3 pages for classification and temporal classification, and 0.5 page for the conclusion.
- Not every notebook figure goes in the report: pick the strongest ones and put plots side by side.
- Report small findings as a sentence with the number.
- Explain the **challenges** of each task and the **reasons** for each choice.
