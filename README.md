# Model Evaluation: A Metric That Chose Itself

## Objective
I tested whether a claim that one model "beats" another holds up once every evaluation number carries an interval and costs are made explicit.

## Methodology
- I fitted three models (logistic regression, random forest, gradient boosting) on 10,000 simulated rows with a known outcome model and scored them on the same 3,000-row test set with four metrics: accuracy at a 0.5 threshold, ROC AUC, average precision, and minimum expected cost when a missed case costs 10 times a false alarm.
- I put a 95% percentile bootstrap interval (1,000 resamples) on every score, and checked how the interval's width depends on the number of test rows.
- I used decision curve analysis, in which a threshold stands for a cost ratio, so the 10 : 1 ratio becomes a threshold of 1/11. I compared each model's net benefit with treating everyone and treating no one.
- I wrote a paired bootstrap for the gap between two models: each resample draws one set of rows and scores both models on those rows.
- I shipped an evaluation module in which every comparison of two models comes with a paired interval.

## Key Findings
- Three different models came out best on one test set. Gradient boosting won on accuracy (0.8923) and average precision (0.7185), the random forest on ROC AUC (0.8980), and logistic regression on expected cost (0.4347). The winner depended on which metric was picked.
- Each score is uncertain. The forest's ROC AUC interval ran from 0.8837 to 0.9120, far wider than the margins between the models.
- Decision curve analysis encoded the costs without a dollar figure. At the 1/11 threshold, logistic regression had a net benefit of 0.1339, against 0.0954 for treating everyone.
- Pairing settled what separate intervals could not. The forest's ROC AUC lead over boosting was 0.0078, with a paired interval from 0.0020 to 0.0135, which excludes zero even though the two models' separate intervals overlapped almost completely.
- The lesson I took: choose the metric from the decision before seeing results, and compare models by a paired interval on their gap rather than by single scores.
