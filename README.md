# Page View Time Series Visualizer

A Python time-series visualization script using `pandas`, `matplotlib`, and `seaborn` on daily freeCodeCamp forum page view data (`fcc-forum-pageviews.csv`) from May 2016 to December 2019.

## What It Generates

* **Line Plot (`draw_line_plot()` -> `line_plot.png`):** Plots daily page views over time after removing the top and bottom 2.5% of values.
* **Bar Plot (`draw_bar_plot()` -> `bar_plot.png`):** Shows average daily page views per month grouped by year (`Years`, `Average Page Views`, with a `Months` legend from January to December).
* **Box Plots (`draw_box_plot()` -> `box_plot.png`):** Renders side-by-side year-wise (`Year-wise Box Plot (Trend)`) and month-wise (`Month-wise Box Plot (Seasonality)`) distributions starting at `Jan`.

## Files

* `time_series_visualizer.py` — Data loading, outlier filtering, and line, bar, and box plot functions
* `main.py` — Runs the visualization functions and executes `test_module.py`
* `test_module.py` — Unit tests for data cleaning, titles, labels, and axis ordering
* `fcc-forum-pageviews.csv` — Daily forum page view dataset

## Run Locally

Open a terminal in the project folder and run:

```bash
python main.py
```
