# Diabetes risk classification

Predicting whether someone has no diabetes, prediabetes or diabetes from health survey answers.

The hard part is that 84% of the 253,680 people are healthy and only 2% have prediabetes. A model that calls everyone healthy is right 84% of the time and useless.

## Results

We trained each model twice: on the data as it is, and on a version where the three groups are the same size.

| Model | Accuracy, as it is | Accuracy, balanced | F1, as it is | F1, balanced |
|---|---|---|---|---|
| KNN | 82.1% | 74.1% | 0.401 | 0.427 |
| Softmax regression | 84.5% | 64.3% | 0.388 | 0.424 |
| Neural network | 84.9% | 73.7% | 0.389 | **0.437** |

F1 here counts all three groups equally. Balancing the data lowered accuracy but raised F1 for every model, because the models stopped ignoring the smaller groups. Even so, 0.437 is low. Our best model finds only 114 of the 926 people with prediabetes in the test set.

0 is healthy, 1 is prediabetes and 2 is diabetes:

![Neural network, trained on the balanced data](assets/fnn_balanced_cm.png)

## Run it

Download the [Diabetes Health Indicators](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset) data from Kaggle and put `diabetes_012_health_indicators_BRFSS2015.csv` in a folder named `dataset`. Then open `src/lab.ipynb`.

## Made by

Badr Elsayed, Abdelrahman Amgad and Adham Anas, for a pattern recognition course at Alexandria University.
