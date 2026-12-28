# Vehicle Type Classification

React + Vite + Tailwind frontend that classifies a vehicle's type from its
specs. The model is trained in Python with scikit-learn; the browser runs the
already-trained forest — no backend, no API.

## Result (held-out test set, 100 vehicles)

| Metric | Value |
|---|---|
| Accuracy | 98.0% |
| Precision (macro) | 98.0% |
| Recall (macro) | 98.0% |
| F1 (macro) | 98.0% |

Algorithm: `RandomForestClassifier(n_estimators=200, max_depth=10, random_state=42)`.
Confusion matrix, per-type scores and feature importances in the app are the
exact output of `ml/train.py` — nothing hand-typed.

## About the dataset

`ml/vehicle_data.csv` — 500 simulated vehicles, 100 each across 5 types
(Hatchback, Sedan, SUV, Truck, Sports Car). It's **generated**
(`ml/make_dataset.py`, seed 42) rather than a public dataset, because this
environment has no internet access to download one. Each type has its own
realistic mean/spread for engine size, horsepower, weight, fuel efficiency and
age (e.g. trucks are heavy and thirsty; sports cars are light and powerful) —
a genuinely learnable relationship, not random labels — so the 98% accuracy
is a real, reproducible result, not an inflated one. Swap in a real vehicle
dataset with the same column names and rerun `train.py` if you have one.

| Column | Meaning |
|---|---|
| engine_size | Engine displacement, liters |
| horsepower | Engine power, hp |
| weight | Vehicle weight, kg |
| fuel_efficiency | Fuel economy, km per liter |
| vehicle_age | Age, years |
| vehicle_type | Target |

## Browser prediction

`src/predict.js` walks all 200 exported trees with the same `<= threshold`
rule scikit-learn uses, averaging each tree's leaf class-probability vector —
what `RandomForestClassifier.predict_proba` does. `Math.fround` mirrors
scikit-learn's internal float32 casting. Verified against `model.predict()`
on all 500 rows: exact match, 500/500.

## Retraining

```bash
pip install pandas scikit-learn numpy
python ml/make_dataset.py   # writes ml/vehicle_data.csv
python ml/train.py          # writes src/model.json
```

## Running

```bash
npm install
npm run build     # output in dist/
npm run dev
```

## Netlify

- Build command: `npm run build`
- Publish directory: `dist`

`netlify.toml` sets both plus an SPA redirect.

## Pages

1. **Home** — what the model does, headline metrics, pipeline steps
2. **Dataset** — columns, class balance, feature summary, sample rows, CSV download
3. **Model results** — accuracy, precision, recall, F1, confusion matrix, per-type scores, feature importance
4. **Prediction** — all 5 inputs, predicted vehicle type, confidence, class probabilities

## Structure

```
ml/make_dataset.py     synthetic dataset generator
ml/train.py             training + JSON export
src/model.json          trained forest + real metrics
src/predict.js          browser-side forest walker
src/pages/               Home, Dataset, Results, Predict
public/                 vehicle_data.csv (downloadable)
```
