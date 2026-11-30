# Week 7 – Overfitting and Model Evaluation

**Question of the week (from the operations manager):** _Which forecast errors hurt the bakery more: leftover bread or sold-out shelves?_

**Canvas focus:** block 4 revisited (Success) · **Skills:** `/review-results`, `diagnose-surprise`

### This week you will ...

* recognise overfitting and counter it with regularization,
* choose a quality criterion (MAE, MAPE, RMSE, R²) that reflects the client’s real costs,
* explain batches, steps and epochs and the basic structure of a neural network.

### Until next session you should ...

* [x] **Extend your dataset** with additional variables relevant for the sales forecast.<br>
* [x] **Keep testing** your baseline model’s predictions on Kaggle.<br>
* [x] **Plant a leak and see whether it is caught:** on a copy of your branch, shuffle the data before splitting (or add a feature that is only known afterwards). Check whether `/review-results` or `diagnose-surprise` catches it, then delete the copy.<br>
* [x] **Watch the videos** listed below (≈ 52 minutes). The PyTorch videos explain the ideas (layers, activation, loss, learning rate, batch and epoch); your team code uses Keras, as the last three videos show, and your agent writes either. Those three predict a series from its past values: fine for tomorrow's forecast, not for the Kaggle year, which has no sales.

**Example code:** [the effect of overfitting and regularization](https://github.com/opencampus-sh/intro-to-data-science-and-ml/blob/main/07_overfitting/overfitting.ipynb). To try out small neural networks in the browser: [TensorFlow Playground](https://playground.tensorflow.org/).

**Self-study:** lesson 6 of [Learn it in seven lessons](https://github.com/steffen74/agentic-data-science/blob/main/docs/lessons.md) covers `/review-results` and `diagnose-surprise`.

**Videos for session 8**

| Lesson / material | Source | Min |
| --- | --- | --- |
| [The ML pipeline](https://learn.deeplearning.ai/specializations/pytorch-for-deep-learning-professional-certificate/lesson/jccg7f67/the-ml-pipeline) | PyTorch Fundamentals, M1 | 5 |
| [Building a simple neural network](https://learn.deeplearning.ai/specializations/pytorch-for-deep-learning-professional-certificate/lesson/uzzlvwov/building-a-simple-neural-network) | PyTorch Fundamentals, M1 | 6 |
| [Activation functions](https://learn.deeplearning.ai/specializations/pytorch-for-deep-learning-professional-certificate/lesson/hllrjryf/activation-functions) | PyTorch Fundamentals, M1 | 6 |
| [Choosing activation functions](https://learn.deeplearning.ai/specializations/machine-learning/lesson/v1drv/choosing-activation-functions) | Advanced Learning Algorithms, W2 | 8 |
| [Loss](https://learn.deeplearning.ai/specializations/pytorch-for-deep-learning-professional-certificate/lesson/rmm5gz/loss) | PyTorch Fundamentals, M2 | 5 |
| [Optimizers and gradients](https://learn.deeplearning.ai/specializations/pytorch-for-deep-learning-professional-certificate/lesson/fwwidi/optimizers-and-gradients) | PyTorch Fundamentals, M2 | 6 |
| [Normalizing inputs](https://www.youtube.com/watch?v=FDCfw-YqWTE) | YouTube (Deep Learning Specialization) | 5 |
| [Preparing features and labels](https://learn.deeplearning.ai/specializations/tensorflow-developer-professional-certificate/lesson/jcly7y/preparing-features-and-labels) | TensorFlow Developer, C4 W2 (Keras) | 4 |
| [Single layer neural network](https://learn.deeplearning.ai/specializations/tensorflow-developer-professional-certificate/lesson/dewpnk/single-layer-neural-network) | TensorFlow Developer, C4 W2 (Keras) | 3 |
| [Deep neural network training, tuning and prediction](https://learn.deeplearning.ai/specializations/tensorflow-developer-professional-certificate/lesson/rm93g1/deep-neural-network-training%2C-tuning-and-prediction) | TensorFlow Developer, C4 W2 (Keras) | 4 |
| **Total** | | **52** |

{% hint style="info" %}
**Deliverable for the operations manager:** one paragraph explaining which error measure you use and why it matches the bakery’s costs.
{% endhint %}

#### Optional

* Advanced Learning Algorithms, W1–W2, the classification view of neural networks in TensorFlow: [Demand Prediction](https://learn.deeplearning.ai/specializations/machine-learning/lesson/pe1tg/demand-prediction) (16 min), [Building a neural network](https://learn.deeplearning.ai/specializations/machine-learning/lesson/pwzk4/building-a-neural-network) (8 min), [Training Details](https://learn.deeplearning.ai/specializations/machine-learning/lesson/p9qte/training-details) (13 min), [Advanced Optimization (Adam)](https://learn.deeplearning.ai/specializations/machine-learning/lesson/qj0t1/advanced-optimization) (6 min), also Welcome, Inference in Code, Data in TensorFlow, TensorFlow implementation, Neurons and the brain, Example: Recognizing Images.
* Supervised ML, W2: Feature scaling, parts 1 and 2 (13 min), as preparation for normalization.

**Estimated workload:** about 11.1 hours (session 1.75 h, videos 1.3 h, tasks 8 h)
