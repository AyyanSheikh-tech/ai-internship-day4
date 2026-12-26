# Day 4 — Error Analysis and Business Conclusion
**Muhammad Ayyan | LogicFast AI Internship**

## 1. Original model
Same 192-row dataset and stratified split as Day 3 (153 train, 39 test; 28 small and 11 large). Preprocessing and fitting use training data only. The target is an order with at least three units; predictors are product, city, weekend, week-of-month and unit price.

The Day 3 logistic model predicts every order as small. Small-order precision is 71.79%, recall 100%, F1 83.58%. Actual large orders are never detected: recall 0%, and undefined precision is reported as zero (F1 0%). The business cannot prepare inventory for large orders using this model.

## 2. Accuracy trap
Keeping all 28 small and randomly sampling 3 of 11 large test orders produces a 31-order demonstration subset with 9.68% large orders. Accuracy increases from 71.79% to 90.32% without changing the model. Large-order recall, precision (reported zero) and F1 remain zero. All three large orders are missed. The subset is used only for demonstration.

## 3. Error records and patterns

**Main grouping: how close the model came**

| Pattern | P(large) | Errors | Order IDs | Data / feature fix |
|---|---|---|---|---|
| Missed by a wide margin | below 0.20 | 7 | ORD-197, 021, 171, 057, 006, 103, 147 | The current fields give little useful signal: add customer type and past order sizes |
| Middle | 0.20 to 0.40 | 2 | ORD-014, 037 (both USB Cable) | Record bundle or promotion exposure |
| Near miss | 0.40 to 0.50 | 2 | ORD-061, 099 | Collect more training orders and choose a decision threshold using training data only |

Most misses (7 of 11) are far from the 0.5 threshold, so a small threshold change would not recover them.

**Second view: by product**
All 11 original wrong predictions have actual label 1 (large) and predicted label 0 (small). The complete records, labels, prices, probabilities and proposed fixes are in wrong_predictions.csv.

| Pattern | Order IDs | Evidence | Proposed fix |
|---|---|---|---|
| Low-price USB cable orders | ORD-197, ORD-014, ORD-103, ORD-099, ORD-037 | 5 errors / 11 USB Cable test orders. Unit price PKR 500–650; P(large) approx. 0.13–0.44. | Gather pre-purchase bundle interest and promotion exposure. |
| Mouse orders with weak positive signal | ORD-021, ORD-057, ORD-006 | 3 errors / 11 Mouse test orders; P(large) approx. 0.15–0.17. Only 15% of training Mouse orders were large. | Collect customer type and prior order-size history. |
| Keyboard orders missed at default threshold | ORD-171, ORD-061, ORD-147 | 3 errors / 8 Keyboard test orders; ORD-061 score 0.477, close to 0.5; other two scores around 0.18–0.19. | Capture business-account purchase history and pre-purchase quote/bulk-request indicators. |

These are descriptive, non-overlapping groups covering all 11 false negatives, not proven causes. Every product with a large test order has zero large-order recall; group error rates reflect the different prevalence of large orders. Headphones and Power Bank have no actual large test cases. The fixes are hypotheses and would require data available before the order quantity is known.

## 4. Measured improvement
A class-balanced Logistic Regression was fitted on the original training rows with the same preprocessing and other settings. No tuning was done on the test set. Both models evaluated on the same 39 test records.

| Measure | Day 3 | Class-balanced |
|---|---:|---:|
| Accuracy | 71.79% | 53.85% |
| Large precision | 0% (undefined reported as 0) | 18.18% |
| Large recall | 0% | 18.18% |
| Large F1 | 0% | 18.18% |
| TN / FP / FN / TP | 28 / 0 / 11 / 0 | 19 / 9 / 9 / 2 |

The improvement caught two additional large orders but introduced nine false alarms and reduced accuracy by 17.95 percentage points. Nine large orders are still missed. This is a limited recall gain, not a general improvement. The test set was previously examined for Day 3 and the error analysis, so the comparison is exploratory rather than a fresh independent estimate.

**Verdict: no, it did not help overall.** Its large-order precision (2 of 11 = 18%) is below the share of large orders in the test set (11 of 39 = 28%), so flagging orders at random would be expected to be right more often.

## 5. Business conclusion
Prioritize large-order recall because missing a large order can cause stockouts, delivery delays or lost sales. Monitor precision to control unnecessary stock preparation. Neither model is ready for deployment. The relative cost of false negatives versus false positives is unknown. Collect more representative orders and pre-purchase customer-history features; evaluate on a new held-out test set. Quantity and total sales must remain excluded from model inputs to avoid leakage.
