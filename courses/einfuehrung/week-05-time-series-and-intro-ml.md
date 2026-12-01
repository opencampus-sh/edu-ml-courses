# Week 5 – Time Series Analysis and Introduction to Machine Learning

**Question of the week (from the operations manager):** _How would I know whether to trust a forecast before using it?_

**Canvas focus:** blocks 4, 8 and 9 (Success, Checks, Experiments) · **Skills:** `data-checks`, `/review-results`, `/to-experiments`, `/implement-experiment`

### This week you will ...

* identify trend, seasonality and autocorrelation, and use differencing and lag variables,
* describe the machine learning procedure: training, validation and test data, parameters and hyperparameters,
* split time series data without leakage, and verify agent-generated analysis code with explicit checks instead of reading every line.

### In the session ...

#### 1. Features and video check

* [x] **One line per team:** has each of you chosen one feature (block 6 of `CANVAS.md`, who builds which in `DECISIONS.md`), and is your analysis plan from `/to-analysis-plan` committed in `issues/`? You need the plan later today. Then the quiz on last week.

#### 2. Review lab: find the planted errors

* [x] **Team review on one computer:** the driver opens [`review_lab_first_forecast.ipynb`](https://github.com/opencampus-sh/intro-to-data-science-and-ml/blob/main/05_time_series/review_lab_first_forecast.ipynb) in the course resources folder (_Sync Changes_ there first) and shares the screen. An agent wrote it; it runs and reports a score. Work through the checklist from the session and add cells that check, for example row counts or dates; your agent may write them.
* [x] **Agent review on another computer:** meanwhile, someone else opens the unchanged notebook, starts a new agent session and runs `/review-results` (in Codex: `$review-results`). Read its review only after your own.
* [x] **Compare:** what did the agent catch, what did it rank differently, is anything in its review wrong?
* [x] **Write one check per problem** you found.

#### 3. Plan your experiments

`/to-experiments` splits your analysis plan into **experiment cards**: one file per experiment in `issues/`, saying what to try, which checks prove it worked, and when it is done. **Card 1** is always the simplest complete run: data in, checks, a simple baseline, a prediction file out. Every later card changes one thing and has a number to beat.

* [x] **The driver runs `/to-experiments`** (in Codex: `$to-experiments`); the team approves the cards; the driver commits and syncs. Card 1 is the end-to-end baseline.
* [x] **Decide your split first:** we recommend validating on the last year before the test year (01.08.2017 – 31.07.2018) and training on everything before it. Record your split in `DECISIONS.md`.

**Slides:**

<figure><img src="../../.gitbook/assets/intro-ds-week-05-slides-preview.png" alt="First slide of session 5" width="300"><figcaption><p><a href="../../.gitbook/assets/intro-ds-week-05-slides.pdf">Open the session 5 slides (PDF)</a></p></figcaption></figure>

### Until next session you should ...

* [x] **Get the Kaggle test file.** Sign in to Kaggle, open the [course competition](https://www.kaggle.com/t/d832497c95d744de915ad9eb80ad9ed6), join it (accept the rules) and download the test file from the _Data_ tab. Everyone needs it, since everyone runs card 1; keep it out of the public repository unless the competition rules allow it. Each test ID encodes date and product group (`YYMMDD` + group, see the [dataset documentation](https://github.com/opencampus-sh/intro-to-data-science-and-ml/blob/main/data/bakery/README.md)).
* [x] **Everyone builds card 1 on their own laptop, without committing.** Sync first, then run `/implement-experiment` (in Codex: `$implement-experiment`): a lag-free baseline (average per product group, weekday and month), evaluated on your validation year, plus a prediction file in the Kaggle format. The test year has no sales, so a model for the submission cannot use recent sales. Watch the new checks go red before they go green, and read the log entry it writes.
* [x] **Compare in one team call:** did everyone get the same checks and about the same validation score? Where you differ, find out why.
* [x] **The driver commits the agreed version** and syncs. Everyone else first throws away their own run (_Source Control_ → _Discard All Changes_), then syncs.
  * Done when all checks are green, `experiments/LOG.md` has the entry, and the driver has committed and synced.
* [x] **Watch the videos** below (≈ 71 minutes). They prepare week 6 (baselines and linear regression); the session 6 video check covers them. The first six videos show the naïve forecast as a baseline, a split by whole years and the error measures (MAE, MSE, RMSE, MAPE) on a made-up series; the others show linear regression. The videos' naïve forecast uses yesterday's value, which works for tomorrow but not for the Kaggle year; that is why your baseline (card 1) is lag-free.

**Example code:** [time series predictions](https://github.com/opencampus-sh/intro-to-data-science-and-ml/blob/main/05_time_series/time_series_predictions.ipynb).

**Self-study:** lesson 5 of [Learn it in seven lessons](https://github.com/steffen74/agentic-data-science/blob/main/docs/lessons.md) covers the end-to-end baseline.

**Videos for session 6**

| Lesson / material | Source | Min |
| --- | --- | --- |
| [Common patterns in time series](https://learn.deeplearning.ai/specializations/tensorflow-developer-professional-certificate/lesson/0kb7sq/common-patterns-in-time-series) | TensorFlow Developer, C4 W1 (time series) | 5 |
| [Train, validation and test sets](https://learn.deeplearning.ai/specializations/tensorflow-developer-professional-certificate/lesson/bvuck2/train%2C-validation-and-test-sets) | TensorFlow Developer, C4 W1 (time series) | 3 |
| [Metrics for evaluating performance](https://learn.deeplearning.ai/specializations/tensorflow-developer-professional-certificate/lesson/gymz4m/metrics-for-evaluating-performance) | TensorFlow Developer, C4 W1 (time series) | 2 |
| [Moving average and differencing](https://learn.deeplearning.ai/specializations/tensorflow-developer-professional-certificate/lesson/k2v9hq/moving-average-and-differencing) | TensorFlow Developer, C4 W1 (time series) | 3 |
| [Trailing versus centered windows](https://learn.deeplearning.ai/specializations/tensorflow-developer-professional-certificate/lesson/2ftili/trailing-versus-centered-windows) | TensorFlow Developer, C4 W1 (time series) | 1 |
| [Forecasting](https://learn.deeplearning.ai/specializations/tensorflow-developer-professional-certificate/lesson/uz3dv5/forecasting) | TensorFlow Developer, C4 W1 (time series) | 4 |
| [What is linear regression?](https://learn.deeplearning.ai/specializations/data-analytics/lesson/d211v/what-is-linear-regression%3F) | Python for Data Analytics, M4 | 6 |
| [Choosing an independent variable](https://learn.deeplearning.ai/specializations/data-analytics/lesson/iz6c1/choosing-an-independent-variable) | Python for Data Analytics, M4 | 3 |
| [Training the model](https://learn.deeplearning.ai/specializations/data-analytics/lesson/qqstl/training-the-model) | Python for Data Analytics, M4 | 5 |
| [Interpreting the output of a regression model](https://learn.deeplearning.ai/specializations/data-analytics/lesson/mqma9/interpreting-the-output-of-a-regression-model) | Python for Data Analytics, M4 | 4 |
| [Prediction](https://learn.deeplearning.ai/specializations/data-analytics/lesson/wjniq/prediction) | Python for Data Analytics, M4 | 4 |
| [Multiple linear regression](https://learn.deeplearning.ai/specializations/data-analytics/lesson/syrdh/multiple-linear-regression) | Python for Data Analytics, M4 | 3 |
| [Training a multiple linear regression model](https://learn.deeplearning.ai/specializations/data-analytics/lesson/t3lwv/training-a-multiple-linear-regression-model) | Python for Data Analytics, M4 | 4 |
| [Interpreting multiple linear regression](https://learn.deeplearning.ai/specializations/data-analytics/lesson/pxhvm/interpreting-multiple-linear-regression) | Python for Data Analytics, M4 | 4 |
| [Modeling with categorical data](https://learn.deeplearning.ai/specializations/data-analytics/lesson/r7nt2/modeling-with-categorical-data) (uses the encoding from week 4) | Python for Data Analytics, M4 | 5 |
| [Prediction: Multiple Linear Regression](https://learn.deeplearning.ai/specializations/data-analytics/lesson/ck910/prediction%3A-multiple-linear-regression) | Python for Data Analytics, M4 | 2 |
| [Evaluating your model](https://learn.deeplearning.ai/specializations/data-analytics/lesson/f3dsf/evaluating-your-model) | Python for Data Analytics, M4 | 5 |
| [LLMs for model iteration](https://learn.deeplearning.ai/specializations/data-analytics/lesson/y4eqr/llms-for-model-iteration) | Python for Data Analytics, M4 | 6 |
| [The linear regression process](https://learn.deeplearning.ai/specializations/data-analytics/lesson/mcybm/the-linear-regression-process) | Python for Data Analytics, M4 | 2 |
| **Total** | | **71** |

{% hint style="info" %}
**Deliverable for the data team:** a short paragraph in your README (for example a section “Split and checks” under the data description) that explains to a technical reader how your data is split and which checks guarantee that the forecast is evaluated fairly.
{% endhint %}

**Optional:** the readings [Nonlinear transformations](https://learn.deeplearning.ai/specializations/data-analytics/lesson/ohxav/nonlinear-transformations) and [Interaction features](https://learn.deeplearning.ai/specializations/data-analytics/lesson/xuh1n/interaction-features) (Python for Data Analytics, M4, 10 minutes each).

**Estimated workload:** about 8.5 hours (session 1.75 h, videos 1.8 h, tasks 5 h)
