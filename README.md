# Week 7 — Forecasting Daily Order Volume

Krish Ram

## Notebook

[Week7-Notebook-forecasting.ipynb](Week7-Notebook-forecasting.ipynb)

## Mean absolute error

MAE is measured in orders.

| Prediction method | Test MAE |
| --- | --- |
| Training average | 28.588892259056507 |
| Naive — previous day | 14.248566079266887 |
| Seasonal naive — same weekday last week | 8.9935921334382 |
| Time-only linear regression | 14.578889617754525 |
| Time + weekday regression | 6.586634849042315 |

## 1.2 — Full year versus first 30 days

The first thing I noticed about these graphs is that they are very spikey. They fluctuate a great deal, which is a lot more noticeable on the 30 day graph due to the shorter window and smaller scope. There is a peak roughly once every 7 days, so presumably there is an important weekly buying cycle that happens in the business we are trying to model. The year-wise graph crowds a bunch of those weekly peaks really close together, so it is a bit harder to read. It's also worth noticing on the year-wise graph that it shows an overall upward trend despite all of that roller-coastery-ness.

## 2.3 — Comparing the baselines

The Training average approach takes the average order volume across the first 300 days and then predicts that number for every day tested. it doesnt account for the weekly highs and lows, and it can't really account for the general increasing sales trend since the average has times when sales were typically lower. 

the naive approach is to just say "today will have as many orders as yesterday" which performs better, but still loses in cases where yesterday happens to be a peak sales day, and tomorrow starts the downslope. 

the seasonal naive approach did the best, because it matches from a given weekday to it's twin a week prior. This means that if sales peak on wednesday every week, then we can look at last wednesday for relatively accurate prediction for what this wednesday will be like. so instead of comparing the peak to the start of the downslope, we can start comparing peak sales days, or even the worst of sales days and gain useful information there! it still doesn't have a great way to deal with the noise we applied, or the upward trend, but it accounts for that weekly pattern.

## 3.2 — Evaluating the time-only regression

my time regression model seems to beat the training average, and just barely falls short of the naive MAE. The naive approach has an mae of 14.24, and the Time Regression has an MAE of 14.57.  so the naive approach and the seasonal naive approaches still win.

in this case, we are drawing a straight line, so we can plot rising trends, but can't keep track of the rising and falling of the weekly cycle. If we wanted to win, we would need both a way to match the weekly cycle, and a way to track the general upward increase in sales.

## 4.2 — Remaining room for improvement

the new model's MAE is ~6.5866. The given MAE floor is 6.0, so we got pretty close! We managed to beat out the seasonal naive aproach whhich was ~8.99 MAE, and I think that there is not so much information can be squeezed out because the model cannot learn the random noise we applied to the data when we generated it. 

## AI disclosure

[ai_use.md](ai_use.md)
