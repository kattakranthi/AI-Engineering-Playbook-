

# Classification Metrics – Visual Learning Guide

## 1. First understand the big picture

Imagine building an AI model that identifies whether an email is spam or not spam.

The model receives an email and predicts:

- Spam
- Not Spam

The model may also provide a confidence score.

Example:

```text
Input: "Congratulations! You won $1 million."

             AI Model
                |
                v
       Spam Classification
                |
                v
       Prediction: SPAM
                |
                v
       Confidence: 95%
```

The model predicts spam with a confidence score of 95%.

But how do we know whether the prediction is correct?

We compare the prediction against the actual answer. This is where the confusion matrix comes in.

---

# 2. What is a Confidence Score?

A confidence score indicates how strongly a model supports its prediction.

For example:

```text
                 AI MODEL
                    |
             Email Classification
                    |
          +---------+---------+
          |                   |
          v                   v
        SPAM               NOT SPAM
          |                   |
          v                   v
      95% confidence       90% confidence
```

Example predictions:

| Email | Prediction | Confidence |
|---|---|---:|
| Email 1 | Spam | 95% |
| Email 2 | Not Spam | 90% |
| Email 3 | Spam | 65% |
| Email 4 | Not Spam | 55% |

### How do we interpret confidence?

- 95%: Model strongly favors this prediction.
- 65%: Model is less certain.
- 55%: Model is only slightly favoring this class.

### Important distinction

A confidence score of 95% does not automatically mean that the model is correct 95% of the time.

A model is well calibrated when predictions made with approximately 90% confidence are correct approximately 90% of the time over a sufficiently large set of predictions.

### Confidence threshold

We can configure a threshold to decide whether a prediction is accepted automatically.

```text
             Model Prediction
                    |
                    v
             Confidence = 85%
                    |
                    v
          Threshold = 80%
                    |
               Is 85 >= 80?
                /       \
              YES        NO
               |          |
               v          v
          Accept       Human Review
```

Example:

- Confidence 95% → accept automatically.
- Confidence 85% → accept automatically.
- Confidence 55% → send for human review.

The threshold depends on the business risk.

For a financial compliance application, we may prefer human review when confidence is low.

---

# 3. What is a Confusion Matrix?

A confusion matrix compares the model's predictions with the actual results.

Let's assume we have 100 emails.

- 45 emails are actually spam.
- 55 emails are actually not spam.

Our model makes predictions for all 100 emails.

### Visual confusion matrix

```text
                         ACTUAL RESULT
                    SPAM          NOT SPAM
                 +-----------+---------------+
PREDICTED SPAM   |           |               |
                 |    TP     |      FP       |
                 |    40     |      10       |
                 +-----------+---------------+
                 |           |               |
PREDICTED        |    FN     |      TN       |
NOT SPAM         |     5     |      45       |
                 +-----------+---------------+
```

Understand each cell:

| Term | Meaning | Example |
|---|---|---|
| TP | True Positive | Predicted spam, actually spam |
| FP | False Positive | Predicted spam, actually not spam |
| FN | False Negative | Predicted not spam, actually spam |
| TN | True Negative | Predicted not spam, actually not spam |

### Understand using simple examples

**True Positive (TP) = 40**

The model correctly identifies 40 spam emails.

**False Positive (FP) = 10**

The model incorrectly classifies 10 legitimate emails as spam.

**False Negative (FN) = 5**

The model misses 5 spam emails and classifies them as legitimate.

**True Negative (TN) = 45**

The model correctly identifies 45 legitimate emails.

### Remember this

- True = Prediction is correct.
- False = Prediction is incorrect.
- Positive = Model predicted the positive class.
- Negative = Model predicted the negative class.

---

# 4. What is Precision?

Precision answers:

**Out of everything the model predicted as positive, how many predictions were actually positive?**

Formula:

\[
Precision = \frac{TP}{TP+FP}
\]

Using our example:

- TP = 40
- FP = 10

\[
Precision = \frac{40}{40+10}
\]

\[
Precision = \frac{40}{50}=0.80
\]

**Precision = 80%**

### Visual understanding

```text
       Model predicted 50 emails as SPAM
                      |
             +--------+--------+
             |                 |
             v                 v
        40 Correct         10 Incorrect
        True Positive      False Positive
             |                 |
             +--------+--------+
                      |
                      v
                 Precision
                    80%
```

### When do we need high precision?

When false positives are expensive.

Examples:

- Legitimate financial transactions should not be incorrectly blocked.
- Legitimate emails should not be moved to spam.
- Legitimate customers should not be incorrectly flagged for fraud.

**Interview explanation:**

Precision measures the correctness of positive predictions. High precision means fewer false positives.

---

# 5. What is Recall?

Recall answers:

**Out of all the actual positive cases, how many did the model successfully identify?**

Formula:

\[
Recall = \frac{TP}{TP+FN}
\]

Using our example:

- TP = 40
- FN = 5

\[
Recall = \frac{40}{40+5}
\]

\[
Recall = \frac{40}{45}=0.8889
\]

**Recall = 88.89%**

### Visual understanding

```text
        Actually 45 emails are SPAM
                     |
            +--------+--------+
            |                 |
            v                 v
        40 Detected        5 Missed
        True Positive      False Negative
            |                 |
            +--------+--------+
                     |
                     v
                   Recall
                  88.89%
```

### When do we need high recall?

When missing a positive case is expensive.

Examples:

- Detecting fraudulent financial transactions.
- Identifying cancer in medical screening.
- Detecting security threats.
- Finding compliance violations.

**Interview explanation:**

Recall measures how many actual positive cases the model successfully identifies. High recall means fewer false negatives.

---

# 6. Precision vs Recall

This is one of the most important concepts in ML interviews.

| Precision | Recall |
|---|---|
| Focuses on false positives | Focuses on false negatives |
| Out of predicted positives, how many are correct? | Out of actual positives, how many were detected? |
| High precision means fewer false alarms | High recall means fewer missed cases |

### Visual comparison

```text
PRECISION

All predicted positive cases
            |
            v
     How many were correct?


RECALL

All actual positive cases
            |
            v
     How many were detected?
```

### Real-world example: Fraud Detection

Suppose a bank's AI model identifies potentially fraudulent transactions.

**Scenario A: High precision**

The bank flags only transactions it is highly confident are fraudulent.

- Fewer legitimate transactions are blocked.
- Some fraudulent transactions may be missed.

**Scenario B: High recall**

The bank tries to detect almost every fraudulent transaction.

- Fewer fraudulent transactions are missed.
- More legitimate transactions may be flagged for review.

The right balance depends on business requirements.

---

# 7. What is F1-Score?

F1-score combines precision and recall into one metric.

It is the harmonic mean of precision and recall.

Formula:

\[
F1 = 2 \times \frac{Precision \times Recall}{Precision+Recall}
\]

Using our example:

- Precision = 0.80
- Recall = 0.8889

\[
F1 = 2 \times \frac{0.80 \times 0.8889}{0.80+0.8889}
\]

\[
F1 \approx 0.8421
\]

**F1-score = 84.21%**

### Visual understanding

```text
              Precision
                 80%
                  |
                  |
                  v
             +---------+
             |         |
             |   F1    |
             |  SCORE  |
             |         |
             +---------+
                  ^
                  |
                  |
                Recall
               88.89%

            F1 = 84.21%
```

### Why harmonic mean?

The harmonic mean penalizes a large difference between precision and recall.

For example:

- Precision = 95%
- Recall = 20%

Even though precision is high, recall is poor.

F1-score helps reflect that imbalance.

### When do we use F1-score?

When we want a balance between precision and recall, particularly when class distribution is imbalanced.

---

# 8. Complete Example – Calculate All Metrics

Let's use our confusion matrix again.

| Metric | Value |
|---|---:|
| True Positive | 40 |
| False Positive | 10 |
| False Negative | 5 |
| True Negative | 45 |
| Total | 100 |

### Calculations

**1. Precision**

\[
\frac{40}{40+10}=80\%
\]

**2. Recall**

\[
\frac{40}{40+5}=88.89\%
\]

**3. F1-score**

\[
2 \times \frac{0.80 \times 0.8889}{0.80+0.8889}=84.21\%
\]

**4. Accuracy**

Accuracy measures the percentage of all predictions that are correct.

\[
Accuracy=\frac{TP+TN}{TP+TN+FP+FN}
\]

\[
Accuracy=\frac{40+45}{100}=85\%
\]

### Final results

| Metric | Result |
|---|---:|
| Accuracy | 85% |
| Precision | 80% |
| Recall | 88.89% |
| F1-score | 84.21% |

---

# 9. How Confidence Threshold Affects Precision and Recall

Suppose we increase the confidence threshold for classifying an email as spam.

```text
              Confidence Threshold
                       |
          +------------+------------+
          |                         |
          v                         v
      Low Threshold             High Threshold
          |                         |
          v                         v
    More emails flagged       Fewer emails flagged
          |                         |
          v                         v
    Usually higher recall     Usually higher precision
    Usually lower precision   Usually lower recall
```

This is a general tendency, not an absolute guarantee for every dataset.

### Example

| Threshold | Precision | Recall |
|---|---:|---:|
| 30% | 65% | 98% |
| 50% | 75% | 92% |
| 70% | 85% | 80% |
| 90% | 95% | 55% |

The model becomes more selective as the threshold increases.

**Important:** These are illustrative values, not measured model results.

---

# 10. How These Metrics Apply to Enterprise AI

Consider an AI-powered compliance document review system.

The model identifies whether a marketing document contains a potential compliance violation.

| Metric | Business interpretation |
|---|---|
| Precision | Of documents flagged as violations, how many really contain violations? |
| Recall | Of all documents that really contain violations, how many did the model identify? |
| F1-score | How well does the model balance precision and recall? |
| Confidence | How strongly does the model support its prediction? |

For compliance, missing an actual violation may be costly. Therefore, we may prioritize recall while maintaining acceptable precision and sending uncertain cases to human reviewers.

These metrics should be calculated against labeled evaluation data, not just the model's self-reported confidence.

---

# 11. Quick Interview Questions

**Q1. What is the difference between precision and recall?**

Precision measures how many predicted positive cases are correct. Recall measures how many actual positive cases are detected.

**Q2. When would you prioritize precision?**

When false positives are expensive, such as incorrectly blocking legitimate financial transactions.

**Q3. When would you prioritize recall?**

When false negatives are expensive, such as missing fraudulent transactions or compliance violations.

**Q4. Why do we need F1-score?**

F1-score combines precision and recall using their harmonic mean. It is useful when we need a balanced metric.

**Q5. Does 95% confidence mean 95% accuracy?**

No. Confidence is associated with an individual prediction. Accuracy is measured across a dataset. Calibration tells us whether predicted confidence levels align with actual correctness rates.

**Q6. What happens when we increase the classification threshold?**

The model generally predicts fewer positive cases. Precision may increase, while recall may decrease.

---

# 12. Memory Tricks

| Concept | Remember it as |
|---|---|
| Confidence | How sure is the model about this prediction? |
| Confusion Matrix | Compare actual results with predicted results |
| Precision | Of predicted positives, how many are correct? |
| Recall | Of actual positives, how many did we find? |
| F1-score | Balance precision and recall |
| Accuracy | How many total predictions are correct? |

## Practice Question

A fraud detection model produces the following results:

- TP = 80
- FP = 20
- FN = 10
- TN = 90

Calculate:

1. Precision
2. Recall
3. F1-score
4. Accuracy

Try calculating the four values before looking them up. The goal is to understand the formulas rather than memorize the answers.

