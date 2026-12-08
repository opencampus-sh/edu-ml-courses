# Week 6 – Baseline Models and Linear Regression

**Question of the week (from the operations manager):** _How much better than “the usual for this weekday and month” can we predict sales?_

**Canvas focus:** blocks 4 and 9 (Success, Experiments) · **Skills:** `/implement-experiment`, `/review-results`, `/to-memo`

### This week you will ...

* explain why every model needs a baseline, and how the naïve forecast from the videos relates to your lag-free baseline,
* interpret a linear model and choose an error measure (MAE, MSE, MAPE),
* explain a model to a non-technical audience without overstating causal claims.

### In the session ...

#### 1. Video check and input

* [x] **Quiz on last week's videos and card 1.** Then: where you are on the skill map, why every model is compared with card 1, which error measure to read, and the Kaggle rules.

#### 2. Your first linear model

Join your team's breakout room. The driver shares the screen and syncs first.

* [x] **Is card 1 done?** Check `experiments/LOG.md`. If not, the driver builds card 1 now with `/implement-experiment` (in Codex: `$implement-experiment`), and the linear model moves to the homework. Your repository's `2_BaselineModel/INSTRUCTIONS.md` may still call a linear regression the baseline: in this course card 1 is your baseline, and every later model goes into `3_Model/`.
* [x] **Form your Kaggle team.** One of you opens the _Team_ tab of the [course competition](https://www.kaggle.com/competitions/bakery-sales-prediction-winter-2026-27), enters your EduHub team number as the team name (for example “Team 13”) and clicks _Send Invitation_ for each of the others; they must have joined the competition first and accept on their own _Team_ tab under _Received Invitations_. At most four members (Kaggle's page says five; the course rule is four). Your team has 5 submissions per day.
* [x] **Submit card 1.** _Submit Prediction_, then upload the prediction file card 1 wrote; if you don't know where it is, ask the agent (its card or log entry names it). This is your first score. If Kaggle rejects the file, give the agent Kaggle's message. The public score covers only part of the test year, so it is not the same as your validation MAPE.
* [x] **Write the linear-model card yourselves and build it.** The driver runs `/to-experiments` (in Codex: `$to-experiments`) and you decide together, as you did for card 1:
  * **Which variables?** Think of what drives bakery sales and what you know the evening before. If you already have a linear-regression card from week 5, update it instead of adding a second one.
  * **What is your decision rule against card 1?** Compare on the same validation rows as card 1, overall and per product group.
  * **Can you predict every Kaggle test ID?** Check what your variables need for the test year, and record any data decision in `DECISIONS.md`.
  * **Where does it go?** A notebook in `3_Model/`, a Kaggle file for this card, and the card linked from block 9 of your canvas.

  If the agent stops or asks something you cannot answer, discuss it as a team before you reply; ask us when you are stuck.
  Then run `/implement-experiment` on the new card. Watch the checks go red, then green; look at the validation MAPE per product group next to card 1. Many first linear models lose to card 1: that is a result, not a failure. At the end the review runs.
* [x] **Give two verdicts** and ask the agent to write both into the card's log entry (line _Verdict_) and into `DECISIONS.md`:
  * **Forecast:** adopted or rejected, by your decision rule.
  * **Finding:** the review's recommendation: _accept_ (the result is valid and worth telling the operations manager), _redo_ (fix what the review found, then run again) or _drop_.
  * Add “finding: accepted” to card 1's entry too, so `/to-memo` can use its score.
* [x] **Submit the linear model** to Kaggle. `/implement-experiment` commits on its own at the end: check the history in _Source Control_, then the driver syncs and the others sync.
  * **Not finished?** The driver commits what is there and finishes card 2 first, before anyone starts their own card.

**Slides:**

<figure><img src="../../.gitbook/assets/intro-ds-week-06-slides-preview.png" alt="First slide of session 6" width="300"><figcaption><p><a href="../../.gitbook/assets/intro-ds-week-06-slides.pdf">Open the session 6 slides (PDF)</a></p></figcaption></figure>

### Until next session you should ...

* [x] **One card each.** Each of you adds one change to the linear model: the feature you built in week 4, or an interaction such as weekday × product group. Write who takes which into `DECISIONS.md`. Sync, then add your card with `/to-experiments`: card 2 plus your change, with your own decision rule against the best linear card so far (also report it next to card 1), your own notebook `3_Model/<your name>-<change>.ipynb`, your own Kaggle file, and your name in the card's file name. Build it with `/implement-experiment`, give the two verdicts, then commit and sync right away.<br>
  Two of you change `experiments/LOG.md`, `CANVAS.md` or `DECISIONS.md` at the same time? In the merge editor choose _Accept Both_. A conflict in a notebook or a CSV file should not happen with your own files; if it does, keep the version from main and ask the agent to run your card again.<br>
  Done when every card has a log entry with both verdicts and is committed.
* [x] **Decide in one team call** which cards you adopt: compare them with card 1 and with each other, per product group. Record the decision in `DECISIONS.md` and submit your single best card to Kaggle (two cards combined are a new card).
* [x] **Explain it to the operations manager.** One of you runs `/to-memo` (in Codex: `$to-memo`) and chooses the decision memo. It writes only from results your team has accepted, asks you for the audience and format first and for your sign-off at the end. It drafts about half a page: rewrite it together into **three sentences**: what drives sales, in plain words; how much better than “the usual” your best model is; what the data cannot tell. Associations in past sales are not causes: write “goes with”, not “causes”. Put the same three sentences into block 11 of the canvas.<br>
  Done when the three sentences are in a README section “For the operations manager”, with the validation MAPE of card 1, the linear model and your best card, committed and synced.
* [x] **Watch the videos** below (≈ 44 minutes): overfitting and regularization, training vs. validation error, and what a single neuron does. The second half of _The problem of overfitting_ uses a classification example (tumour sizes): skim it. The _cost J_ in the videos is the error the model minimises on the training data, for a linear regression the MSE.

Short on time? Your own card and the team call first; the memo is one person's job. Session 7 is on 15 December; on 22 December you meet for project work in your teams.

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
