# Our Twelve Points goes to... Armenia at the Eurovision Song Contest, 2006–2022

**DS116 Data Visualization — American University of Armenia**
Meri Harutyunyan and Zhanna Ashughyan

## The question

To what extent are Armenia's Eurovision results driven by consistent "friendly" voting from
neighbours and the diaspora, rather than by the song itself, and is Armenia different from other
countries in this respect?

## Main finding

**Friends give Armenia a head start, but they do not explain its ups and downs.**

- Armenia qualified from 10 of its 13 semi-finals (rank 10 of 40 countries) and finished 4th twice (2008, 2014).
- Once song quality is removed, Georgia (+6.5), Russia (+6.2), France (+4.9), Turkey (+4.7) and Bulgaria (+4.1) give Armenia more points per show than the rest of Europe gives the same song. Azerbaijan has given Armenia 0 points in 18 shows.
- Armenia's friend network is the 9th strongest of 45 countries, yet removing its five best friends' votes costs it only 1.8 places on average, a typical amount, and changed its qualification only once (2013).

## Files

| File | What it is |
|---|---|
| `Project_Report.pdf` | The project story: question, data, method, findings, discussion and limitations (no code) |
| `EurovisionAnalysis.Rmd` | The full analysis in R Markdown, with every step explained |
| `EurovisionAnalysis.pdf` | The knitted analysis (code, charts and explanations) |
| `data/` | `votes.csv`, `contestants.csv`, `countries.csv` |

## Data

MIRoVision dataset (Burgoyne, Spijkervet & Baker, ISMIR 2023), the maintained version of the
Eurovision Song Contest Dataset: <https://github.com/Amsterdam-Music-Lab/mirovision>
(folder `data/CSV`, commit `d70e25d`). The files are included unchanged.

## How to reproduce

1. Download or clone this repository and open the folder in RStudio.
2. Install the packages once:

   ```r
   install.packages(c("tidyverse", "scales", "ggrepel", "knitr", "rmarkdown", "colorspace",
                      "sf", "rnaturalearth", "rnaturalearthdata"))
   ```

3. Open `EurovisionAnalysis.Rmd` and press **Knit** (a LaTeX installation is needed for PDF
   output, for example `tinytex::install_tinytex()`).
