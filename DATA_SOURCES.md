# Data sources

## MovieLens latest small (`ratings.csv.gz` and `movies.csv.gz`)

| | |
|---|---|
| Files | `data/ratings.csv.gz`, 100,836 ratings in 4 columns, 680,426 bytes compressed and 2,483,723 bytes once decompressed. `data/movies.csv.gz`, 9,742 titles in 3 columns, 165,956 bytes compressed and 484,688 bytes once decompressed. Both committed |
| Source | GroupLens Research at the University of Minnesota, https://grouplens.org/datasets/movielens/, archive https://files.grouplens.org/datasets/movielens/ml-latest-small.zip |
| What it is | Ratings from 610 MovieLens users chosen at random among those with at least 20 ratings, made between March 29, 1996 and September 24, 2018, in a snapshot GroupLens generated in September 2018. MovieLens is a film recommendation site where members rate films from half a star to five stars |
| Terms | The GroupLens usage licence in the archive's `README.txt`. Research use is allowed. Redistribution, transformations included, is allowed under the same conditions. Commercial or revenue bearing use needs permission from GroupLens, no endorsement by the University of Minnesota or GroupLens may be stated or implied, and publications must cite the paper below |
| Citation | F. Maxwell Harper and Joseph A. Konstan. 2015. The MovieLens Datasets. History and Context. ACM Transactions on Interactive Intelligent Systems 5, 4, Article 19. https://doi.org/10.1145/2827872 |
| Accessed | June 24, 2024, when the archive was downloaded. The terms in `README.txt` and on the GroupLens page were read again on June 27, 2024 |
| SHA 256 | archive `696d65a3dfceac7c45750ad32df2c259311949efec81f0f144fdfb91ebc9e436`, `ratings.csv.gz` `46f3a000ddf7884c4ed500b178bbabc66340a530a656bac060f2d3f4ee651dcf`, `movies.csv.gz` `8bfe333f10b9bbaed29c9c1327a28900930b80aa5da76fccf604795bd6e1726e` |

The terms allow redistribution under the same conditions, so both files are committed and the notebooks run offline. The rows are unchanged from the archive. The archive ships the files with Windows line endings, and the committed copies use LF. Both files are compressed with gzip, without a file name or time stamp in the header, which keeps the ratings well under the 2,048 KB limit of the pre-commit hook. pandas reads the compressed files directly. The archive also holds `tags.csv` and `links.csv`, which no notebook uses and which are left out.

GroupLens describes this snapshot as a development dataset that may change over time and that is not meant for shared research results. The numbers in this project describe this snapshot only, identified by the hashes above.

### Columns

`ratings.csv.gz`

| Column | Meaning | Use |
|---|---|---|
| `userId` | anonymous MovieLens user id, read as `user_id` | the viewer |
| `movieId` | MovieLens film id, read as `item_id` | the title |
| `rating` | stars, 0.5 to 5 in steps of 0.5 | ignored by most models, which read every rating as a watch. The collaborative filtering notebook tests readings of the stars, and the reranker uses a smoothed average rating of each title |
| `timestamp` | when the rating was made, in Unix seconds | the time split, the trending row and the recency features |

`movies.csv.gz`

| Column | Meaning | Use |
|---|---|---|
| `movieId` | MovieLens film id, read as `item_id` | the key |
| `title` | title with the release year in brackets, such as `Matrix, The (1999)` | the notebooks take the year out into its own column and move a trailing article to the front for display |
| `genres` | genres joined by a vertical bar, or `(no genres listed)` | genre profiles, diversity, the reranker's genre affinity and the embedding plots |

### Data audit

The counts come from the exploratory notebook.

| Check | Value |
|---|---|
| Ratings, viewers and rated titles | 100,836, 610 and 9,724 |
| Titles in `movies.csv.gz` never rated | 18 |
| Missing values | 0 |
| Viewer and title pairs rated twice | 0 |
| Titles without a release year in the title | 13 |
| Fewest ratings by one viewer | 20 |
| Mean and median rating | 3.50 and 3.5 stars |
| First half star rating | May 15, 2003 |
| Viewers whose ratings all fall on one day | 362 of 610 |
| Titles rated once | 3,446 (35.4%) |
| Share of ratings on the most rated fifth of titles | 77.0% |

### What the data cannot show

A rating is not a play. Most ratings are of films the member chose to watch, often typed long after watching, and 362 of the 610 viewers rated everything in one sitting, so a timestamp marks when a rating was typed. Every result treats a rating as a watch, and a service with play logs would see different numbers.

The viewers are a random set of MovieLens members with at least 20 ratings. Nobody with fewer ratings is in the file, so it says nothing about casual users, and no notebook scores a viewer on a first visit. The site, the catalog and the audience are mostly American and the catalog is mostly Hollywood films.

Most viewers rate for a short time and leave, so a time split can score only 8 to 22 viewers in each yearly window. The test years from 2008 to 2018 hold 190 scored episodes from 72 viewers, and every interval in the notebooks is wide for that reason.

The genres are the only description of content, and a title carries 2.26 genres on average. Genre is a coarse stand in for taste.

## Looked at and not used

* MovieLens 1M, https://grouplens.org/datasets/movielens/1m/, has about ten times as many ratings, most made within a single year, which would give far more scored viewers. Its terms forbid redistribution without separate permission, so it cannot be committed, and the notebooks would no longer run offline from the repository. It is left for a later comparison run from a local download.
* MovieLens 25M and the full latest dataset are too large to commit and too slow for the dense item to item models here.
