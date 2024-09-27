# Movie Recommender

The notebooks build and test recommenders for the one personalized row of ten titles on the home screen of a video on demand service, using the MovieLens `ml-latest-small` ratings. Popularity, a trending row, item and user kNN, EASE, implicit ALS and a two stage reranker are scored on the same yearly time split, where every model trains only on ratings made before a January 1 cutoff and is judged on what returning viewers rated in the following year. Further notebooks look past accuracy at catalog coverage, novelty and feedback loops, at what the title embeddings learn and whether viewers' tastes drift, and at the rows and reasons that four example viewers would see.

![Python](https://img.shields.io/badge/python-3.12-blue)

## The question

A service with room for one row of ten titles can show everyone the most watched titles at no cost. The project asks whether a model that reads each viewer's history finds more of what the viewer goes on to watch, by a margin larger than the noise, and what such a row does to the catalog and to the viewer's experience. The notebooks break that into smaller questions. How much future does a random or last rating split leak? How far do the cheapest rows get? Do collaborative models beat a row that weights recent ratings, and does the ranking of models hold from year to year? Can a reranker combine taste with recency, and which features does it use? What do the rows cost in coverage and novelty, and what happens when a model retrains on its own recommendations? Why does each example viewer get each title?

## The data

`data/ratings.csv.gz` and `data/movies.csv.gz` are MovieLens `ml-latest-small` from GroupLens, 100,836 ratings from 610 viewers on 9,724 rated titles between March 1996 and September 2018. A rating stands in for a watch throughout. Most viewers rate for a short time, and 362 of the 610 made every rating on a single day, so a time split can score few people. The yearly cutoffs from 2002 to 2018 give 95 validation episodes from 2002 to 2007 and 190 test episodes from 2008 to 2018, an episode being one viewer in one year, from 72 test viewers. A title needs at least 5 earlier viewers to be recommended, and 31.8% of the targets fall on titles below that line and count as misses for every model. [DATA_SOURCES.md](DATA_SOURCES.md) gives the source, the GroupLens terms, the citation, the hashes and the audit of the files.

## Results

Every row is scored with nDCG@10 on the 190 test episodes. The intervals come from 1,000 bootstrap resamples of the 72 test viewers, each with all of that viewer's episodes, and comparisons are paired within episodes. Settings were chosen on the validation years only.

| Row | Setting chosen on validation | nDCG@10 on the test years (95% interval) | Paired gain over trending (95% interval) |
|---|---|---|---|
| Random titles | n/a | 0.0208 (0.0124 to 0.0300) | n/a |
| All time popularity | n/a | 0.0844 (0.0615 to 0.1110) | -0.1000 (-0.1446 to -0.0614) |
| Item kNN | 20 neighbours | 0.1066 (0.0797 to 0.1394) | -0.0778 (-0.1205 to -0.0327) |
| Implicit ALS | 128 factors | 0.1105 (0.0788 to 0.1472) | -0.0740 (-0.1224 to -0.0328) |
| EASE | penalty 50 | 0.1159 (0.0867 to 0.1522) | -0.0685 (-0.1144 to -0.0263) |
| User kNN | 20 neighbours | 0.1318 (0.0991 to 0.1709) | -0.0526 (-0.0990 to -0.0079) |
| Trending, popularity weighted by recency | half life of 180 days | 0.1844 (0.1413 to 0.2328) | n/a |
| Two stage, EASE and trending candidates reranked by gradient boosting | 150 candidates, 18 features | 0.203 (0.150 to 0.255) | 0.019 (-0.012 to 0.052) |

The trending row beats every collaborative model, and leads the all time row in all 11 test years. On validation EASE had matched it, at 0.1719 against 0.1665, and the ranking of models changes so much from year to year that two test years agree with a mean rank correlation of 0.30. The two stage row scores highest and gains 0.087 over the EASE order it starts from, but its gain over the trending row has an interval that includes zero, so 72 viewers cannot separate the two. The reranker runs on freshness. Shuffling the days since a title's first rating costs 0.0929 nDCG@10, and retraining without the five personal scores gives 0.211, no worse than the full model. The 150 candidates hold 30.7% of later ratings, which caps any reranker.

The experiments add the following.

| Experiment | Result |
|---|---|
| Leakage of simpler splits | A random 10% holdout trains on 50.1% of ratings made later on average, and holding out each viewer's last rating on 53.6% |
| A row counted a year too early | The trending row falls from 0.1844 to 0.1398, and the all time row barely moves |
| Fewer viewers in training | EASE scores 0.1110 with 206 viewers and 0.1159 with 610, so more data would not close the gap |
| Reading the stars | Training EASE only on ratings at or above each viewer's own mean raises nDCG@10 by 0.0194 (0.0008 to 0.0372), and centring the stars lowers it to 0.0932 |
| Taste drift | EASE on the last 20 ratings never beats EASE on the whole history, and the next year's genres resemble the earlier history in 72.8% of episodes |
| What a viewer would notice | An EASE row differs from the trending row in 8.2 of 10 slots on average |
| Popularity penalty | A penalty of 0.2 adds half a bit of novelty for 0.0085 nDCG@10, while a penalty of 0.5 costs 0.0326 |
| Feedback loop | Eight rounds of retraining on accepted recommendations raise the share of ratings on the 100 most rated titles from 18.2% to 29.3% under popularity and 23.6% under EASE, and a popularity penalty of 0.5 lowers it to 16.9% |
| Item embeddings | The ten nearest titles share a genre 85.4% of the time against 54.8% at random, sit a median of 2 years apart in release year, and vector length tracks popularity with a rank correlation of 0.95 |

## The notebooks

Read the notebooks in this order. Each one reads its files from `data/`, builds its own windows and fits every model it shows with seed 42, so any notebook also runs on its own. The run times come from the committed run and move with the load on the machine.

| Notebook | Question it answers | Run time |
|---|---|---|
| [Exploratory Data Analysis](notebooks/Movie_Recommender_Exploratory_Data_Analysis_%28EDA%29.ipynb) | What does a rating mean, how unevenly are ratings spread, how much do simpler splits leak, and how many viewers can a yearly time split score? | about 20 seconds |
| [Baselines and the Evaluation Harness](notebooks/Movie_Recommender_Baselines_and_the_Evaluation_Harness.ipynb) | How is a row scored, how far do the popularity and trending rows get, what does pairing buy, and how fast does a row go stale? | about 15 seconds |
| [Collaborative Filtering Models](notebooks/Movie_Recommender_Collaborative_Filtering_Models.ipynb) | Do item kNN, user kNN, EASE or ALS beat the trending row, does the ranking hold across years, would more viewers help, and should the stars be read per viewer? | about five minutes, most of it fitting ALS |
| [Two Stage Reranker](notebooks/Movie_Recommender_Two_Stage_Reranker.ipynb) | How much can a reranker gain at most, does it beat its parts, which features carry it, and how much history does it need? | about three and a half minutes |
| [Beyond Accuracy](notebooks/Movie_Recommender_Beyond_Accuracy.ipynb) | What do the rows do to coverage, novelty, diversity and popularity bias, who gains from personalization, and what does a feedback loop do? | about two and a half minutes |
| [Item Embeddings and Taste Drift](notebooks/Movie_Recommender_Item_Embeddings_and_Taste_Drift.ipynb) | What do ALS title vectors encode, and does reading only a viewer's recent ratings help viewers whose taste moves? | about two minutes |
| [Scoring the Example Viewers](notebooks/Movie_Recommender_Scoring_the_Example_Viewers.ipynb) | What row and reasons do four example viewers get, and how does the row change when one title leaves or joins the history? | about 20 seconds |

## Quickstart

```bash
make setup       # uv sync --locked into .venv
make notebooks   # rerun every notebook in place and keep the outputs
make check       # ruff, then execute every notebook without saving
```

The data is committed, so nothing needs the network after `make setup`. `uv run jupyter lab` opens the notebooks when jupyterlab is installed in `.venv`. The project does not list jupyterlab as a dependency, so on a fresh setup `uv run --with jupyterlab jupyter lab` adds it for that session only. `make help` lists every target.

## Project structure

```text
Movie-Recommender/
├── data/
│   ├── README.md              terms and citation for the MovieLens files
│   ├── movies.csv.gz          9,742 titles with genres, gzip compressed
│   └── ratings.csv.gz         100,836 ratings, gzip compressed
├── notebooks/
│   ├── Movie_Recommender_Exploratory_Data_Analysis_(EDA).ipynb
│   ├── Movie_Recommender_Baselines_and_the_Evaluation_Harness.ipynb
│   ├── Movie_Recommender_Collaborative_Filtering_Models.ipynb
│   ├── Movie_Recommender_Two_Stage_Reranker.ipynb
│   ├── Movie_Recommender_Beyond_Accuracy.ipynb
│   ├── Movie_Recommender_Item_Embeddings_and_Taste_Drift.ipynb
│   └── Movie_Recommender_Scoring_the_Example_Viewers.ipynb
├── .gitattributes
├── .gitignore
├── .pre-commit-config.yaml
├── DATA_SOURCES.md
├── Makefile
├── README.md
├── pyproject.toml
└── uv.lock
```

## Tech stack

| Part | Choice |
|---|---|
| Language | Python 3.12 |
| Environment | uv with `uv.lock` |
| Data | pandas, NumPy, SciPy sparse matrices |
| Models | EASE, item and user kNN and implicit ALS written in NumPy, histogram gradient boosting from scikit-learn for the reranker, PCA for the embedding map |
| Plots | seaborn on matplotlib |
| Notebook execution | Jupyter through nbclient and ipykernel |
| Lint and format | ruff, pre-commit |

## Limitations and next steps

The test years hold 190 episodes from 72 viewers, because most MovieLens members rate for a day and leave. Intervals are wide, the ranking of models changes from year to year, and the two stage row cannot be told apart from the trending row. Ratings stand in for plays and are often typed years after watching, so every score describes rating behaviour on one American film site, and nothing here scores a viewer on a first visit. The catalog rule leaves 31.8% of targets on titles no model may recommend, and the candidate list holds less than a third of later ratings, so retrieval limits every model more than ranking does.

Genres are the only description of content. The diversity measures, the drift study and the genre checks in the scoring notebook rest on 19 coarse labels. The feedback loop is a simulation in which viewers accept titles by position alone.

The next steps follow from those limits. MovieLens 1M has far more returning viewers in a single year and would give the comparison between the reranker and the trending row a real chance, though its terms forbid committing it, so it would be read from a local download. A retrieval stage that adds recent and fresh titles to the EASE candidates should raise the ceiling more than any reranker change. The gain from training EASE on above average ratings, and the cheap first steps of the popularity penalty, deserve a test on a second period before either changes a model.
