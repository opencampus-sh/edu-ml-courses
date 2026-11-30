# Week 6 – Baseline Models and Linear Regression

**Question of the week (from the operations manager):** _How much better than “same as last week” can we predict sales?_

**Canvas focus:** blocks 4 and 9 (Success, Experiments) · **Skills:** `/implement-experiment`, `/review-results`, `/to-memo`

### This week you will ...

* explain why every model needs a baseline, and implement a naïve forecast,
* interpret a linear model and its cost functions (MAE, MSE),
* explain a model to a non-technical audience without overstating causal claims.

### Until next session you should ...

* [x] **Keep two baselines:** “same weekday last week” for the realistic next-day forecast, evaluated on your validation data, and a lag-free baseline (for example the average per product group, weekday and month) for the Kaggle submission, which covers a year without recent sales.<br>
* [x] **Add further variables,** each as its own experiment card, reviewed with `/review-results` before it is adopted. Find a linear model that maximises the adjusted R² on the training data.<br>
* [x] **Document the linear model** in the baseline model folder of your team repository.<br>
* [x] **Watch the videos** listed below (≈ 44 minutes): overfitting and regularization, training vs. validation error, and what a single neuron does.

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
**Deliverable for the operations manager:** your three-sentence explanation of the model, added to the README together with the scores of the baseline and the linear model.
{% endhint %}

#### Optional

* Supervised ML, W1: [Cost function formula](https://learn.deeplearning.ai/specializations/machine-learning/lesson/qormh/cost-function-formula) (9 min; *Cost function with regularization* builds on the cost J it introduces), [Cost function intuition](https://learn.deeplearning.ai/specializations/machine-learning/lesson/hjz4u/cost-function-intuition) (15 min), Visualizing the cost function (8 min), [Gradient descent](https://learn.deeplearning.ai/specializations/machine-learning/lesson/cw4o0/gradient-descent) (8 min), Gradient descent intuition (7 min), [Learning rate](https://learn.deeplearning.ai/specializations/machine-learning/lesson/vs3kf/learning-rate) (9 min), Gradient descent for linear regression (6 min).
* Supervised ML, W3: [Regularized linear regression](https://learn.deeplearning.ai/specializations/machine-learning/lesson/taxej/regularized-linear-regression) (8 min, the update formulas).

**Estimated workload:** about 10.9 hours (session 1.75 h, videos 1.1 h, tasks 8 h)
