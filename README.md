# 🏠 House Price Prediction — Simple Linear Regression

A machine learning project that predicts house prices based on size (sq ft) using Simple Linear Regression. Built as part of the **Horizon Intern — ML Project B**.

---

## 📁 Project Structure

```
├── house_prediction.ipynb   # Main notebook (EDA + model + evaluation)
├── house_data.csv           # Synthetic dataset (200 samples)
├── house_price_plots.png    # Output visualizations
└── README.md
```

---

## 📊 Dataset

- **Features:** `Size_sqft` (500–4000 sq ft)
- **Target:** `Price_USD`
- **Samples:** 200 (synthetically generated with `numpy`, seed=42)
- **Formula:** `Price = 50,000 + 150 × Size + noise`

---

## ⚙️ Workflow

1. **Generate Dataset** — Synthetic data saved to `house_data.csv`
2. **Split Data** — 80% train / 20% test
3. **Train Model** — `sklearn` LinearRegression
4. **Evaluate** — MAE, RMSE, R²
5. **Visualize** — 4-panel plot (distribution, regression line, actual vs predicted, residuals)
6. **Predict** — Sample predictions for custom house sizes

---

## 📈 Model Performance

| Metric | Value |
|--------|-------|
| MAE    | ~$12,000 |
| RMSE   | ~$15,000 |
| R²     | ~0.97 |

> *Exact values may vary slightly on each run.*

---

## 🔍 Sample Predictions

| Size (sq ft) | Predicted Price |
|-------------|----------------|
| 800         | ~$170,000       |
| 1200        | ~$230,000       |
| 1800        | ~$320,000       |
| 2500        | ~$425,000       |
| 3500        | ~$575,000       |

---

## 🛠️ Requirements

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

---

## 🚀 Run

```bash
jupyter notebook house_prediction.ipynb
```

---

## 📚 Libraries Used

- `numpy`, `pandas` — data handling
- `matplotlib`, `seaborn` — visualization
- `scikit-learn` — model training & evaluation

---

## 👤 Author

**Jatin Kumar**
Machine Learning Intern — Horizon

[![LinkedIn](linkedin.com/in/jatin-kumar211)

---

## 📝 Project Info

| **Project Type** | Internship — ML Project B |
| **Organization** | Horizon |
| **Domain** | Machine Learning / Regression |
| **Language** | Python 3 |
| **Status** |  Completed |

---

> *This project was built for learning purposes as part of an ML internship program. The dataset is synthetically generated.*
