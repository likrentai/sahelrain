# Predicting summer rain in the western Sahel

How early can the sea tell us, and how sure can we be? A prediction study for Senegal, southern Mauritania, western Mali and the land next to them. A machine learning model learns from sea temperatures and rain since 1911 and is tested once on 21 summers it has never seen.

- **Interactive page:** https://likrentai.github.io/sahelrain/
- **Prediction study:** https://likrentai.github.io/sahelrain/prediction-study.html

**This is a study for learning, not an official forecast.** For decisions, use the seasonal forecasts of the national weather services and AGRHYMET.

## What it finds

The guess to beat is a summer like the average of the last 10. All values are for the rain from July to September.

- **The sea speaks late.** Sea temperatures up to April add nothing useful. A sign of help appears in May and June, and it becomes clear only from July, when the rain is already falling.
- **In the final test the help was small.** On the summers of 2006 to 2026 the seas up to June removed 10% of the squared error (90% range -19% to 32%); the average miss fell from 52 to 50 mm. The seas up to May did not help (-12%). A second rain record, CHIRPS, does not add support (-3% on 19 summers).
- **The range is honest.** The middle 80 of the 100 drops, about 160 mm wide, held the real summer in 17 of 21 years. Sorting them into dry, normal and wet was no better than saying one third each.
- **The rain used to reach much further inland.** Near Chinguetti the line of 100 mm a year ended about 30 km south of the town in 1950 to 1965, and about 160 km south of it in 2006 to 2025.

The study does not explain why the rain has shifted. It gives a short overview of published explanations, with references.

One real prediction will follow in early July 2027 and will be scored in early December 2027, whatever the result. If no 2027 prediction appears on the page after July 2027, the study ends with the results already published.

## How it is built

| Notebook | What it does |
|---|---|
| 00feasibilitycheck | Downloads the data, checks the rain records and compares the models with the spring seas. |
| 01howearly | Predicts every practice year (1941 to 2005) month by month to find when the sea begins to help. |
| 02finaltest | Opens the hidden summers, 2006 to 2026, and scores the model once. |
| 03webdata | Writes the 100 drops of every summer for the page. |
| 04rainbelt | Measures how far inland the rain reached, and writes the two maps. |
| 05rain3d | Prepares the rain of northern and central Africa for the 3D view. |
| 06predictionstudy | Draws the charts in the prediction study. |

The model is a ridge regression on five sea temperature indices plus the average rain of the last 10 years. Principal components of the ocean map and a random forest were compared with it on the practice years. Every summer is predicted using only the years before it.

To run the notebooks: create a Python 3 virtual environment, `pip install -r requirements.txt`, and run them in order. They download their inputs (about 700 MB in all), which are not in this repository.

The pages are plain HTML and JavaScript and open without a server. The 3D view uses three.js (docs/lib) and needs WebGL. The rain on it is measured; the clouds and the paths of the moist air are drawn.

## Limits

21 test summers leave a wide range around every score. Few rain gauges remain in the area. The prediction is one average for a large area and says nothing about when the rain starts or stops. The full list is in the prediction study.

## Data and credits

- **Rain:** GPCC Precipitation Analysis Monthly Version 2025, Deutscher Wetterdienst (Rustemeier et al. 2025, doi 10.5676/DWD_GPCC/MONTHLY_V2025_100).
- **Sea temperature:** ERSST v6, NOAA.
- **Second rain record:** CHIRPS v2, Climate Hazards Center, UC Santa Barbara.
- **Coasts and borders:** Natural Earth (public domain). They carry no opinion on disputed areas.

This is an independent project, not affiliated with or endorsed by any of the sources.

## Licence

Code (notebooks and the HTML pages): MIT, see LICENSE. The processed data in docs/data are derived from the sources above and remain under their terms. three.js (docs/lib): MIT, Copyright three.js authors. Fonts in docs/fonts (Bricolage Grotesque, Newsreader): SIL Open Font License.

Lik Ren Tai, December 2026
