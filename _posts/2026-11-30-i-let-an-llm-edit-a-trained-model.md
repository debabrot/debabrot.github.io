---
title: "I Let an LLM Edit a Trained Model. Plain ML Still Won."
categories:
    - Machine Learning
    - LLM
tags:
    - lightgbm
    - llm
    - experiments
layout: single
---

# I Let an LLM Edit a Trained Model. Plain ML Still Won.

A while back I came across [a post on X](https://x.com/rikiyatakehi/status/2117313742891327994) and the [blog behind it](https://rikiyat.github.io/blog/weight-space-programming/). Researchers at MIT had an LLM fix a small Qwen model by editing its weights directly. No gradient descent, no training. The LLM changed 0.016% of the weights and the model's math score jumped from 8% to 48%.

That sounded absurd. An LLM suggesting features or techniques, sure. But editing the weights themselves?

So I wanted to know: can the same trick improve an ordinary supervised model?

## Scaling the idea down

My first plan was to let the LLM rewrite a model outright. The budget killed that quickly.

Next, I tried putting the LLM inside training, choosing the next best split at each step. Also too expensive. One of my LightGBM models had about 15,000 leaves, and just describing them took around 600K tokens per call :D

So I settled on something a solo researcher can afford. Freeze a trained LightGBM model, and let the LLM edit the values of **at most 10 leaves**. It can't see the whole model; it searches the leaves with a small tool, the way you'd query a database.

I tested two versions:

* **LLM picks the leaves**, and ridge regression sets the new values.
* **LLM picks the leaves and the values.**

Both were compared against what a data scientist would normally do: a numerical optimizer with the same 10-leaf budget, the untouched model, and simply retraining on the extra data. Two datasets (a synthetic delivery-time dataset and California Housing), five seeds each, and the rules written down before the first LLM call.

## What happened

![Change in test error vs. the untouched model](/assets/images/tree_surgery/fig1_test_rmse_change.png)

* When the LLM only picked leaves, the model came out **exactly as good as before**, within ±0.03%.
* When it also picked the values, the model got **slightly worse** (+0.4% to +0.6% error).
* **Retraining** was the only thing that clearly helped (−1.8% error on California Housing).

The second point is the interesting one:

![Better on the data it saw, worse on new data](/assets/images/tree_surgery/fig2_calibration_vs_test.png)

The LLM's edits improved the model on the data it could see, then hurt it on new data. It fit noise. Ridge regression shrinks edits toward zero to avoid exactly that; the LLM had no such instinct.

Hiding the feature names (`f0`, `f1`, …) made almost no difference. Knowing that a column is "rain_mm" didn't help it choose.

The whole run cost **$0.65** with DeepSeek V4.1 Flash.

## What I still wonder

This isn't the full experiment. I ran one of the three planned runs per seed, with one cheap model. The complete version, with three runs per seed, a frontier model like Claude Fable 5.2, and a test on a model that's deliberately broken, would cost well over $100. As a solo experiment, that's where I stopped.

So the open question: would the full version change the answer? A stronger model might spot what a cheap one misses, especially in a model with real problems to fix.

If it does, it's worth paying for, but only where the gain is worth more than the bill. Retraining costs almost nothing. A $100 LLM edit makes sense only when the model's mistakes are expensive: pricing, fraud or demand forecasting, where a 1% gain is real money.

For now: the boring approach wins.

Code, data, and every LLM response (rerunnable without an API key): [tree-surgery on GitHub](https://github.com/debabrot/research-llm-model-optimization/tree/v0.4-preliminary).
