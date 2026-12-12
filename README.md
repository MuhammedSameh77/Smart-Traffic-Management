# Smart Traffic Management: Genetic Algorithms, Genetic Programming and Ensemble Learning

Individual course project (Project C: Smart Traffic Management). The project uses real vehicle-count data from 6 urban crossings to compare three techniques on one traffic problem:

- **Genetic Algorithm (GA):** optimises time-of-day green durations for a signalised intersection.
- **Genetic Programming (GP):** evolves an adaptive rule that decides when to switch the signal.
- **Ensemble learning:** combines Ridge, Random Forest and Gradient Boosting to predict the next 5-minute vehicle count.

Because the dataset holds only vehicle counts, signal control is evaluated in a small simulator of one two-phase intersection driven by the real counts.

## Key results (test days)

| Method | Avg wait per vehicle | vs Fixed 30/30 | vs Best fixed |
| --- | --- | --- | --- |
| Fixed 30/30 (baseline) | 19.20 s | n/a | n/a |
| Best fixed plan (20 s / 15 s) | 12.54 s | 34.7% lower | n/a |
| GA (time-of-day plans) | 11.53 s | 39.9% lower | 8.1% lower |
| **GP (evolved rule)** | **8.37 s** | **56.4% lower** | **33.3% lower** |

The evolved GP rule is `qr - (qg * 8) > 0`: switch the signal when the queue waiting on red is more than eight times the queue still on green (after a 10 s minimum green). It beats the GA in 27 of 28 test scenarios.

Traffic prediction (test days, average over the 6 crossings):

| Model | MAE | RMSE |
| --- | --- | --- |
| Ensemble (average) | 10.88 | 16.06 |
| Random Forest | 10.87 | 16.14 |
| Ensemble (stacking) | 11.15 | 16.30 |
| Gradient Boosting | 11.23 | 16.60 |
| Ridge | 11.64 | 17.11 |
| Naive: last reading | 12.47 | 18.27 |
| Naive: same time yesterday | 21.47 | 33.38 |

## Project structure

```
Smart Traffic Management Project/
├── README.md
├── requirements.txt
├── .gitignore
├── Dataset/
│   └── traffic-prediction-dataset.csv     # raw data (Kaggle), never edited
├── Dataset Processed/
│   ├── clean_all_56_days.csv              # cleaned data, all 56 days (used by the EDA)
│   ├── clean_full.csv                     # cleaned data, days 26 to 55 (used for modelling)
│   ├── train.csv                          # days 26 to 41  (16 days)
│   ├── val.csv                            # days 42 to 48  (7 days)
│   └── test.csv                           # days 49 to 55  (7 days)
├── Notebooks/
│   ├── Preprocessing.ipynb                # inspection, cleaning, final split
│   ├── EDA.ipynb                          # exploratory analysis
│   └── Model.ipynb                        # simulator, baselines, GA, GP, ensemble, results
└── Reports/
    ├── control_results.csv                # control comparison table
    ├── control_by_hour.png                # average wait by method and time of day
    ├── best_solutions.txt                 # best fixed plan, GA plans and GP rule
    └── (final report)
```

## Dataset

[Road traffic prediction dataset](https://www.kaggle.com/datasets/annsanababy/road-traffic-prediction-dataset) (Kaggle, annsanababy): vehicle counts from induction-loop sensors at 6 urban crossings, one reading every 5 minutes for 56 days (16,128 rows, 6 columns, no timestamp column). Download `traffic-prediction-dataset.csv` and place it in `Dataset/`.

## Method overview

1. **Preprocessing.** No nulls were found. Column names were stripped of spaces, half-values (.5, in 24% of rows) were rounded down, and duplicates were kept (repeated zero rows are real zero counts; deleting rows would break the time order). Days 0 to 25 were excluded because about 12 hours of each day are recorded as zero (probably missing data). The remaining 30 days are split in time order into 16 / 7 / 7 days.
2. **Simulator.** One intersection with two approaches (north-south = Cross 1, east-west = Cross 6). One scenario is a 1-hour window at hours 2, 8, 12 or 18 of the daily cycle. Arrivals are random (Poisson) with rates from the real counts (demand scale 0.7); the arrivals of each scenario are generated once with a fixed seed so every method faces identical traffic.
3. **Baselines.** Fixed 30/30, and the best single fixed plan from a grid search on the training scenarios.
4. **GA.** 8 genes (green times for 4 periods), tournament selection, uniform crossover, Gaussian mutation, fitness = average wait + 0.1 x vehicles still queued.
5. **GP.** Expression trees over `qg`, `qr`, `t` and constants with 6 functions (add, sub, mul, protected div, max, min); same fitness plus a size penalty.
6. **Ensemble.** Ridge, Random Forest and Gradient Boosting predict the next 5-minute count of each crossing; combined by averaging and by stacking.

## How to run

1. Create an environment with Python 3.13 and install the packages:

   ```
   pip install -r requirements.txt
   ```

2. Put the raw CSV in `Dataset/`.
3. Open the notebooks from the `Notebooks/` folder (paths are relative, `../Dataset/...`) and run them in this order:
   1. `Preprocessing.ipynb` creates the files in `Dataset Processed/`.
   2. `EDA.ipynb` reads those files and draws the exploratory plots.
   3. `Model.ipynb` builds the simulator, runs the baselines, the GA, the GP and the ensemble, and writes the result files to `Reports/`.

Approximate running times on a laptop: GA 70 s, GP 2 minutes, ensemble 15 s.

## Reproducibility

- Random seed 42 for the GA, GP, scenario arrivals and the scikit-learn models.
- All parameters (demand scale 0.7, discharge 1.5 vehicles/s, lost time 4 s, green 10 to 60 s, GA and GP settings) are defined in the first cells of `Model.ipynb`.
- Validation and test scenarios are never used during evolution or model fitting.

## Limitations

- The intersection is simulated; two of the six crossings stand in for its two approaches.
- The GP rule needs queue lengths, which the dataset does not record.
- GA and GP were each run once (seed 42).
- Only 30 clean days remain, and Cross 2 traffic drifts upward from training to test.
- The ensemble forecasts are not fed into the signal controllers.

## References

- Holland, J. H. (1975). Adaptation in Natural and Artificial Systems. University of Michigan Press.
- Koza, J. R. (1992). Genetic Programming. MIT Press.
- Breiman, L. (2001). Random forests. Machine Learning, 45(1), 5-32.
- Friedman, J. H. (2001). Greedy function approximation: a gradient boosting machine. Annals of Statistics, 29(5), 1189-1232.
- Wolpert, D. H. (1992). Stacked generalization. Neural Networks, 5(2), 241-259.
- Pedregosa, F. et al. (2011). Scikit-learn: machine learning in Python. JMLR, 12, 2825-2830.