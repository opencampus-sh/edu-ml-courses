# Week 6 – Baseline Models and Linear Regression

**Question of the week (from the operations manager):** _How much better than “the usual for this weekday and month” can we predict sales?_

**Canvas focus:** blocks 4 and 9 (Success, Experiments) · **Skills:** `/implement-experiment`, `/review-results`, `/to-memo`

### This week you will ...

* explain why every model needs a baseline, and how the naïve forecast from the videos relates to your lag-free baseline,
* interpret a linear model and its cost functions (MAE, MSE),
* explain a model to a non-technical audience without overstating causal claims.

### In the session ...

#### 1. Video check and input

* [x] **Quiz on last week's videos and card 1.** Then: where you are on the skill map, why every model is compared with card 1, which error measure to read, and the Kaggle rules.

#### 2. Your first linear model

Join your team's breakout room. The driver shares the screen and syncs first.

* [x] **Is card 1 done?** Check `experiments/LOG.md`. If not, the driver builds card 1 now with `/implement-experiment` (in Codex: `$implement-experiment`), and the linear model moves to the homework.
* [x] **Form your Kaggle team.** One of you opens the _Team_ tab of the [course competition](https://www.kaggle.com/competitions/bakery-sales-prediction-winter-2026-27), names the team after your EduHub team number (for example “Team 13”) and invites the others, who accept. At most four members; your team has 5 submissions per day.
* [x] **Submit card 1.** _Submit Prediction_, upload the prediction file card 1 wrote. This is your first score. The public score covers only part of the test year, so it is not the same as your validation MAPE.
* [x] **Add the linear-model card and build it.** The driver pastes this prompt into the agent:

  > Add one experiment card, in the same place and format as our other cards: a linear regression on product group, weekday and month, plus our features from block 6 of CANVAS.md that are known the evening before. No lagged sales. Decision rule: adopt if the validation MAPE is at least 1 point below card 1 and no product group is more than 2 points worse. Every Kaggle test ID needs a prediction: if a feature has gaps on test days, stop and ask us how to fill them. Link the card from block 9.

  Then run `/implement-experiment` on the new card. Watch the checks go red, then green; look at the validation MAPE per product group next to card 1. At the end the review runs. **Give two verdicts:** for the forecast (adopt or reject, by your decision rule) and for the finding (is the result valid and worth telling the operations manager: accept or drop). Ask the agent to write both into the log entry and `DECISIONS.md`.
* [x] **Submit the linear model** to Kaggle. The driver commits and syncs; the others sync.

### Until next session you should ...

* [x] **Build two or three more cards, one per person** (at most three per team). Each of you takes one variable or interaction, from block 6 of the canvas or your week 4 feature; write who takes which into `DECISIONS.md`. Sync, add your card with the prompt above (replace the change with yours, for example “add school holidays to the linear model”), build it with `/implement-experiment`, give the two verdicts, then commit and sync right away. If two of you change `experiments/LOG.md` or `CANVAS.md` at the same time and get a conflict, keep both entries.<br>
  Done when every card has a log entry with both verdicts and is committed.
* [x] **Decide in one team call** which cards you adopt: compare them with card 1 and with each other, per product group. Record the decision in `DECISIONS.md` and submit your best model so far to Kaggle.
* [x] **Explain it to the operations manager.** One of you runs `/to-memo` (in Codex: `$to-memo`) and chooses the decision memo. It writes only from results your team has accepted, asks you for the audience and format first and for your sign-off at the end. It drafts about half a page: rewrite it together into **three sentences**: what drives sales, in plain words; how much better than “the usual” your best model is; what the data cannot tell. Associations in past sales are not causes: write “goes with”, not “causes”.<br>
  Done when the three sentences are in a README section “For the operations manager”, with the validation MAPE of card 1, the linear model and your best card.
* [x] **Watch the videos** below (≈ 44 minutes): overfitting and regularization, training vs. validation error, and what a single neuron does.

{% hint style="info" %}
**Submission deadline on EduHub: 1 March 2027.** Kaggle closes on **19 January 2027 at 16:00**, when the final presentations start. You may add public data (holidays, school holidays, events) if you name each source in your README.
{% endhint %}

**Example code:** [linear regression with statsmodels](https://github.com/opencampus-sh/intro-to-data-science-and-ml/blob/main/06_linear_regression/linear_regression_ols.ipynb) and [interaction effects](https://github.com/opencampus-sh/intro-to-data-science-and-ml/blob/main/06_linear_regression/interaction_effect.ipynb).

**Videos for session 7**

| Lesson / material | Source | Min |
| --- | --- | --- |
| [The problem of overfitting](https://learn.deeplearning.ai/specializations/machine-learning/lesson/sxviw/the-problem-of-overfitting) | Supervised ML: Regression and Classification, W3 | 11 |
| [Addressing overfitting](https://learn.deeplearning.ai/specializations/machine-learning/lesson/uvrrw/addressing-overfitting) | Supervised ML: Regression and Classification, W3 | 8 |
| [Cost function with regularization](https://learn.deeplearning.ai/specializations/machine-learning/lesson/hoqqk/cost-function-with-regularization) | Supervised ML: Regression and Classification, W3 | 9 |
| [Diagnosing bias and variance](https://learn.deeplearning.ai/specializations/machine-learning/lesson/y39ou/diagnosing-bias-and-variance) | Advanced Learning Algorithms, W3 | 11 |
| [The building blocks of neural networks](https://learn.deeplearning.ai/specializations/pytorch-for-deep-learning-professional-certificate/lesson/fwwidpj7/the-building-blocks-of-neural-networks) | PyTorch Fundamentals, M1 | 5 |
| **Total** | | **44** |

{% hint style="info" %}
**Deliverable for the operations manager:** three sentences in the README section “For the operations manager”: what drives sales, how much better than “the usual” your best model is, and what the data cannot tell, with the validation MAPE of card 1, the linear model and your best card.
{% endhint %}

#### Optional

* Supervised ML, W1: [Cost function formula](https://learn.deeplearning.ai/specializations/machine-learning/lesson/qormh/cost-function-formula) (9 min; *Cost function with regularization* builds on the cost J it introduces), [Cost function intuition](https://learn.deeplearning.ai/specializations/machine-learning/lesson/hjz4u/cost-function-intuition) (15 min), Visualizing the cost function (8 min), [Gradient descent](https://learn.deeplearning.ai/specializations/machine-learning/lesson/cw4o0/gradient-descent) (8 min), Gradient descent intuition (7 min), [Learning rate](https://learn.deeplearning.ai/specializations/machine-learning/lesson/vs3kf/learning-rate) (9 min), Gradient descent for linear regression (6 min).
* Supervised ML, W3: [Regularized linear regression](https://learn.deeplearning.ai/specializations/machine-learning/lesson/taxej/regularized-linear-regression) (8 min, the update formulas).

**Estimated workload:** about 10.9 hours (session 1.75 h, videos 1.1 h, tasks 8 h)
