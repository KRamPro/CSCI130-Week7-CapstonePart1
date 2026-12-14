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

## Week 8 — Neural network experiments

### All results — best to worst

MAE is measured in orders.

| Prediction method | Test MAE |
| --- | --- |
| Large network with weekdays | 6.47701025476744 |
| Small network with weekdays | 6.477251343634627 |
| Time + weekday regression | 6.586634849042315 |
| Seasonal naive | 8.9935921334382 |
| Naive | 14.248566079266887 |
| Small network, time only | 14.53650772780961 |
| Time-only linear regression | 14.578889617754525 |
| Training average | 28.588892259056507 |

### 2.2 — Final-layer activation

I think that we are predicting an order volume rather than choosing a class. The output needs to be a quantity instead of a probability. Softmax makes the outputs sum to 1, so a single output would always be 1. If the final layer is left without an activation, that lets it output the predicted number of orders.

### 3.1 — Make it bigger: observations

it looks like the larger network did nominally better than the smaller one, but the results are almost identical between the two. I think that these results support the general prediction that the model has learned most of the stuff that it can from this data!

### 3.2 — Starve it: observations

removing the weekday flags did make the model significantly less accurate. The MAE went up to over 14.5! the Time Only experiment also performed at about 14.5. The model still had the day but it didn't learn and extend the week's patterns. it seems like giving the model information mattered a lot more than just making it bigger, and better information to draw relationships from is better than 'more' information.

### 4.1 — Did the neural network win?

the best MAE was the large network with the weekdays provided, followed by the small network. Something interesting is that the time and weekday regression is also pretty close to the noise floor. Both networks scored around ~6.48, with the regression scoring ~6.59. The large model had the smallest MAE, but I don't think that those first three best models have very substantial differences between them since they were all pretty tightly clustered. I don't think that there is much room for improvement there.

At the scale this assignment is working at though I think that the extra complexity of deploying a model is negligible. at a much larger scale though I think that how complex a deployment is and the tradeoffs in accuracy at four or more decimal places become important considerations. If those same best three options deliver similar predictive performance, the easiest one to use probably wins.

### 4.2 — What actually made the difference?

I think that weekday information made much more of a difference than model size did. Making the model bigger barely changed the MAE, but removing the weekday information took the small model from an MAE of ~6.48 to well over 14. The weekday information to the regression model brought it back down to ~6.59. Across both kinds of model, it seems like explicitly telling it which days belonged together helped much more than just giving it more space to learn relationships.

I think that's relevant to my prior predictions that the model is constrained by the information rather than by the model network's capacity to learn. In this experiment, the smaller model has enough capacity when we give it weekday information, but without it the network didn't learn the pattern well enough to predict the test days.

I think that if this were a real project then I would spend more time understanding the data and trying to figure out what information I could get to help the model predict better before just reaching for a larger model size. For a business, that may be something like including holidays or promotions that are happening? I suspect with more of that information then the model might be better to adapt to changes in circumstances.

### 4.3 — When would you reach for the network?

The model networks seem to be useful when the relationships in question are hard to define explicitly. In the image classification problem in Assignment 5, for example, an image has lots of pixel values. Recognizing something depends on how those pixels relate to each other. a CNN can learn things like edges and shapes without needing to spell out every visual difference ourselves. That gives us a reason to reach for these systems despite the added complexity.

The forecasting problem is different though. Data was generated from a rising trend, a repeating cycle, and some random noise. We made a regression based on day and weekday flags and it could already describe most of the predictive structure. the network had more room to learn more complex relationships but it didn't seem to need it.

I think that starting with a more simple model and checking what it misses is a good entry place into solving a problem like this. If there were useful patterns that the simpler approach couldn't capture then a network would be worth it. Here though, it's interesting because the regression did nearly as good. I'm not sure I see a reason to make actually deploying the system more difficult for the small improvement measured...

## AI disclosure

[ai_use.md](ai_use.md)
