![[AI 2026-09-23 22.09.58.excalidraw]]


- [x] Linear Regression
- [x] Logistic Regression
- [x] K Nearest Neighbours
- [x] Decision Tree Classifiers
- [x] Naive Bayes
- [x] K means clustering

# Naive Bayes

$$P(A|B) = P(A\cap B)/P(B)$$
## Bayes Theorem
$$P(A|B) = \frac{P(B|A) * P(A)}{P(B)}$$

$$P(A|B) \alpha {P(B|A) * P(A)}$$
$$P(G | O, T, H, W) = P(O|G) * P(O) * P(T|G) * P(T) * P(H|G) * P(H) * P(W|G) * P(W)$$
$$P(\bar G | O, T, H, W) = P(O|\bar G) * P(O) * P(T|\bar G) * P(T) * P(H|\bar G) * P(H) * P(W|\bar G) * P(W)$$

# Metrics


|                    | Actual Positive | Actual Negative |
| ------------------ | --------------- | --------------- |
| Predicted Positive | True Positive   | False Positive  |
| Predicted Negative | False Negative  | True Negative   |

$$Precision(P) = \frac{TP}{TP+FP}$$
$$Recall(R) = \frac{TP}{TP+FN}$$
$$F1 Score(F1) = \frac{P*R}{P+R}$$
$$Accuracy = \frac{TP+TN}{TP+FP+TN+FN}$$
