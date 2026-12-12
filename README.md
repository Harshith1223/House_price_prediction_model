# House Price Prediction

Estimates the **price per square foot** of homes in Bengaluru from area, rent, locality, BHK, bathrooms, parking and facing direction. It's served through a Streamlit app, with Docker and Kubernetes files for deployment.

**Stack:** Python, scikit-learn, pandas, Streamlit, Docker, Kubernetes

## Results

Linear regression on a 225-row dataset, from the saved notebook runs:

| Notebook | RMSE (₹/sq ft) | R² |
|---|---|---|
| `template.ipynb` (baseline) | 1297 | 0.77 |
| `log_transformations.ipynb` (log of rent and area) | 1244 | 0.83 |

Each run was tested on a different random split of only 21 homes, so treat these as rough figures. The gap between them may not be a real improvement.

## Run the app

```bash
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
streamlit run app/app.py
```

Or with Docker:

```bash
docker build -t house-price .
docker run -p 8501:8501 house-price
```

Open http://localhost:8501. The app shows the model's output as "Predicted Price"; it's the price per square foot, not the total.

To deploy on Kubernetes, run `kubectl apply -f deployment.yaml -f service.yaml`.

## Project structure

```
app/         Streamlit app
data/        Bengaluru house price dataset
notebooks/   Data exploration, preprocessing and training
src/         Training scripts (unfinished)
model.pkl    Trained model used by the app
```

## To do

- Move the working training code from the notebooks into `src/`, which still has unfinished templates
- Use a fixed random seed and cross-validation for reliable scores
