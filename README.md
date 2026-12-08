# ⚡ Electricity Price Direction Prediction with GridSearchCV

A RandomForest classifier that predicts whether the electricity price will go **UP** or **DOWN** in the New South Wales (Australia) electricity market, tuned with GridSearchCV.

## 📊 Dataset

- Source: [OpenML — electricity](https://www.openml.org/d/151)
- Size: 45,312 rows, 8 features
- Target: price UP or DOWN (binary classification)
- Context: in the NSW market, prices are set every 5 minutes based on supply and demand

## 🔧 Methods

- Python, scikit-learn, pandas
- RandomForestClassifier
- GridSearchCV (cv = 5)
- Streamlit dashboard to show the results

## 📈 Results

| Model | Test accuracy |
|---|---|
| Baseline (default parameters) | 0.9062 |
| Tuned (GridSearchCV) | 0.9064 |

Best parameters: `n_estimators=200`, `max_depth=None`

## 💡 Conclusion

GridSearchCV did not improve accuracy in a meaningful way (0.9062 → 0.9064), because RandomForest's default settings already work well on this dataset. This shows that hyperparameter tuning does not always give a big improvement, and it is worth checking the baseline first.

## 🚀 Getting started

```bash
pip install -r requirements.txt
streamlit run app.py
```

**Author:** Dostonbek Ashirov
