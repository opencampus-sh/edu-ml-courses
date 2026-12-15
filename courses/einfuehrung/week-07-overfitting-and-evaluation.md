# Week 7 – Neural Networks and Overfitting

**Question of the week (from the operations manager):** _Can a neural network forecast better than “the usual for this weekday and month”, and what does it take?_

**Canvas focus:** block 9 (Experiments) · **Skills:** `/to-experiments`, `/implement-experiment`, `debug-training`, `training-protocol`, `/review-results`

{% hint style="success" %}
**The guided part is done.** Until session 6 every team learned the skills and ran the whole pipeline once, with tight tasks. From now on your team chooses its own cards and improves its pipeline where it wants: features, data decisions, models. Week 10 is the presentation. The [skill process](skills.md#how-the-skills-work-together) shows where you are: in the experiment loop.
{% endhint %}

### This week you will ...

* explain how a neural network extends your linear model (neurons, layers, activation) and how it learns (loss, batch, epoch, learning rate),
* read training and validation loss curves, recognise overfitting and counter it with a lever (size, epochs and early stopping, dropout, L2),
* build and tune a neural network as an experiment card and compare it fairly with card 1 and your best linear card.

This week runs for three weeks: session 7 on 15 December, project work in your teams on 22 December (without us), session 8 on 5 January.

### In the session ...

#### 1. Video check, input and demo

* [x] **Quiz on last week's videos.** Then: from a linear model to a neural network, how a network learns, how to see and stop overfitting, and a live demo: the agent builds a network card.

#### 2. Your team's network card

Join your team's breakout room. The driver shares the screen and syncs first.

* [x] **Write the network card yourselves.** The driver runs `/to-experiments` (in Codex: `$to-experiments`) and you decide together:
  * **Which inputs?** The features you adopted so far. Categories such as product group and weekday go in one-hot, as in your linear cards. Embeddings come in session 8.
  * **Which first network?** Small is fine: a `BatchNormalization()` layer first (it normalises all inputs inside the model; the homework video _Normalizing inputs_ explains why normalising helps), then two hidden layers of 16 neurons with ReLU, one output neuron without activation; loss MSE, optimizer Adam, Keras' default batch size (32), at most 300 epochs with early stopping on the validation loss (patience 20, keep the best weights).
  * **Scale the sales too.** The network predicts sales standardised with the mean and standard deviation of the training rows; scale its predictions back to euros before you compute the MAPE and write the Kaggle file. Then the starting loss is about 1, as `debug-training` expects; with sales in euros it would be in the tens of thousands.
  * **What is your decision rule?** Against your best card so far, on the same validation rows as card 1, overall and per product group. A network gives slightly different results with each start (each *seed*), so train with three seeds and compare the means: it counts as better only if the difference is larger than the spread between the seeds.
  * **What is your compute budget, and how will you search?** How many training runs each of you allows yourself, for example 15. A run is one training of the network from start to stop: debug steps and seed repeats count. Search one setting at a time, with a few values (the learning rate in steps of ten: 0.01, 0.001, 0.0001). Write both on the card; `/to-experiments` asks for them.
  * **Who owns which lever?** One per member, recorded in `DECISIONS.md`. Take them in this order, most important first:
    1. _inputs_ (which features go in, and how they are normalised),
    2. _learning rate, batch size and epochs_,
    3. _size_ (layers, neurons),
    4. _regularisation_ (dropout, L2, early stopping; start with `Dropout(0.2)` or an L2 factor of 0.001).

    Two of you: two levers each (1 and 3, 2 and 4). Three: levers 1, 2 and 4. Four: all four.
  * **Where does it go?** A folder of its own in `3_Model/`, for example `3_Model/card-05-network/`, with the notebook, any code the card needs and its Kaggle file. A card never imports code from another card's folder, so its result stays the same whatever the next card changes. Link the card from block 9 of your canvas.

  If the agent stops or asks something you cannot answer, discuss it as a team before you reply; ask us when you are stuck.
* [x] **Start building it.** The driver runs `/implement-experiment` on the new card. Before it trains anything, the agent runs the `debug-training` checks step by step and shows you the evidence for each: it fixes the seed, shows a batch of inputs next to their labels, checks the starting loss, names the number to beat (card 1) and tries to overfit one batch (32 rows) on purpose. Then it trains and shows the training and validation loss over the epochs.
* [x] **Commit and sync.** `/implement-experiment` commits on its own; the driver syncs, the others sync. **Not finished?** The driver commits what is there; you finish the card together on 22 December.

**Slides:**

<figure><img src="../../.gitbook/assets/intro-ds-week-07-slides-preview.png" alt="First slide of session 7" width="300"><figcaption><p><a href="../../.gitbook/assets/intro-ds-week-07-slides.pdf">Open the session 7 slides (PDF)</a></p></figcaption></figure>

### Until next session you should ...

* [x] **Before 22 December: watch video block 1** below (≈ 52 minutes): what a network is and how it learns, normalising inputs, and a network in Keras. The PyTorch videos explain the ideas; your team code uses Keras, as the last three videos show, and your agent writes either. Those three predict a series from its past values: fine for tomorrow's forecast, not for the Kaggle year, which has no sales. _Choosing activation functions_ suggests ReLU at the output for targets that cannot be negative, such as sales; an output without activation works as well and is the course default.
* [x] **22 December, project work in your team: finish the network card.** At the usual time (16:00–17:45), without us. If you can, meet in person in our usual course room; otherwise set up your own online call (Zoom, Teams or whatever your team uses; a free Zoom call ends after about 40 minutes, so start a second one). In a fresh agent session, open the card and ask the agent to continue `/implement-experiment` where the log stops: the `debug-training` sequence until it shows the loss curves and names the regime: _underfitting_ (both losses high), _overfitting_ (validation loss rises while training loss falls) or _good fit_. A validation loss slightly below the training loss is common with dropout or batch normalisation (they act only during training): not a leak by itself. Train the final version with three seeds, as your decision rule says. Look at the validation MAPE overall and per product group next to card 1 and your best linear card, give the two verdicts (forecast adopted or rejected; finding accept, redo or drop), and submit the network's Kaggle file. A network that loses to card 1 is a result, not a failure: the tuning cards come next.<br>
  Done when the card has a log entry with both verdicts, is committed and synced, and has a Kaggle score.
* [x] **After 22 December: watch video block 2** (≈ 35 minutes): how to tune, the scale for learning rates, dropout, bias and variance in networks, early stopping. The first video uses PyTorch; the settings have the same names in Keras.
* [x] **One tuning card each,** on the lever you own. Sync, then add your card with `/to-experiments`: the team's network card plus your change, your decision rule against the team's network card, your own folder `3_Model/card-NN-<your name>-<lever>/` (start it as a copy of the team card's folder, then make your one change), your own Kaggle file in it, your name in the card's file name. Build it with `/implement-experiment` on your own laptop and stay within your compute budget. Before you claim that your change is better, ask the agent to train your final version and the team card with **three different seeds** each (`training-protocol`): a difference smaller than the spread between seeds is not an improvement. Give the two verdicts, then commit and sync right away.<br>
  Two of you change `experiments/LOG.md`, `CANVAS.md` or `DECISIONS.md` at the same time? In the merge editor choose _Accept Both_.<br>
  Done when every tuning card has a log entry with both verdicts and is committed.
* [x] **Decide in one team call** before 5 January which tuning cards you adopt (combining two adopted changes is a new card). Record it in `DECISIONS.md`, submit your best network to Kaggle, and fill the table for the operations manager (deliverable below); one of you commits it.
* [x] **Bring one real question.** Post one question each in the course Element room by 4 January: something that did not work, or a curve or result you could not explain. Session 8 starts from your questions and adds embeddings with a live demo.

Short on time? The team card on 22 December and your own tuning card first. On the free Codex plan, long training runs use up your usage window: debug with a few epochs, and train fully only the runs you compare.

**Words the videos use differently:** early stopping in Keras is `EarlyStopping(monitor="val_loss", patience=20, restore_best_weights=True)`: it watches the validation loss, not the training loss. _keep\_prob_ 0.8 in the dropout video is `Dropout(0.2)` in Keras (Keras gives the share dropped). The _dev set_ is your validation period. An _iteration_ is one batch step, not an epoch. Keras' default batch size is 32. The L2 factor in Keras is not the same number as the video's λ.

{% hint style="info" %}
**Kaggle closes on 19 January 2027 at 16:00**, when the final presentations start. **Submission deadline on EduHub: 1 March 2027.**
{% endhint %}

**Video block 1, before 22 December**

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
| **Block 1** | | **52** |

**Video block 2, before your tuning card**

| Lesson / material | Source | Min |
| --- | --- | --- |
| [Tuning hyperparameters](https://learn.deeplearning.ai/specializations/pytorch-for-deep-learning-professional-certificate/lesson/8bbx05/tuning-hyperparameters) | PyTorch for Deep Learning, C2 M1 | 7 |
| [Using an appropriate scale](https://www.youtube.com/watch?v=cSoK_6Rkbfg), first half: stop where β comes in | YouTube (Deep Learning Specialization) | 5 |
| [Dropout layers](https://www.youtube.com/watch?v=ARq74QuavAo) | YouTube (Deep Learning Specialization) | 7 |
| [Bias/variance and neural networks](https://learn.deeplearning.ai/specializations/machine-learning/lesson/svfir/bias-variance-and-neural-networks) | Advanced Learning Algorithms, W3 | 10 |
| [Other regularization methods](https://www.youtube.com/watch?v=BOCLq2gpcGU), from 2:44 (early stopping) | YouTube (Deep Learning Specialization) | 6 |
| **Block 2** | | **35** |

{% hint style="info" %}
**Deliverable for the operations manager:** a table in the README section “For the operations manager”: card 1, your best linear card and your best network, validation MAPE overall and per product group, and one sentence on whether the network beats “the usual” and by how much.
{% endhint %}

#### Optional

* [Why regularization reduces overfitting](https://www.youtube.com/watch?v=NyG-7nRpsW8) (7 min), if you own L2; [Understanding mini-batch gradient descent](https://www.youtube.com/watch?v=-_4Zi8fCZO4) (11 min), if you own learning rate, batch size and epochs; [Tuning process](https://www.youtube.com/watch?v=AXDByU3D1hA) (7 min); [Why do we need activation functions?](https://learn.deeplearning.ai/specializations/machine-learning/lesson/zoezq/why-do-we-need-activation-functions%3F) (5 min).
* Advanced Learning Algorithms: [Advanced Optimization (Adam)](https://learn.deeplearning.ai/specializations/machine-learning/lesson/qj0t1/advanced-optimization) (6 min), [Demand Prediction](https://learn.deeplearning.ai/specializations/machine-learning/lesson/pe1tg/demand-prediction) (16 min) and [Training Details](https://learn.deeplearning.ai/specializations/machine-learning/lesson/p9qte/training-details) (13 min), the classification view of networks.
* TensorFlow Developer C4 W4: [Train and tune the model](https://learn.deeplearning.ai/specializations/tensorflow-developer-professional-certificate/lesson/dewpnec/train-and-tune-the-model) (3 min).
* **Example code:** [a network in Keras](https://github.com/opencampus-sh/intro-to-data-science-and-ml/blob/main/08_neural_networks/neural_net_estimation.ipynb) and [with dropout](https://github.com/opencampus-sh/intro-to-data-science-and-ml/blob/main/08_neural_networks/neural_net_estimation_with_dropout.ipynb) (house prices with a random split: fine there, not for your time series; they train for only 20 epochs, without early stopping and without scaling the target, so their scores are worse than your card's), [overfitting and regularization](https://github.com/opencampus-sh/intro-to-data-science-and-ml/blob/main/07_overfitting/overfitting.ipynb) with linear models.
* **Try overfitting in the browser:** in [TensorFlow Playground](https://playground.tensorflow.org/) choose a regression data set and some noise, build a large network and watch the test loss rise while the training loss falls; then remove neurons, add L2 regularization or stop earlier.
* **Plant a leak and see whether it is caught:** on a copy of your branch, add the check from session 6 (no feature uses sales from less than 365 days before the row's date; tested by shuffling the sales of the evaluated year and asserting the features do not change), then plant a leak (shuffle before splitting, or a feature known only afterwards). Does the check, `/review-results` or `diagnose-surprise` catch it? Delete the copy afterwards. Lesson 6 of [Learn it in seven lessons](https://github.com/steffen74/agentic-data-science/blob/main/docs/lessons.md).

**Estimated workload:** about 13.3 hours over three weeks (session 1.75 h, videos 1.5 h, tasks 10 h, of which about 2 h on 22 December)
