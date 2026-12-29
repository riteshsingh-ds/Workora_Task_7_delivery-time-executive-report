# Food Delivery Time Prediction — Management Report

**Question:** How accurately can we predict food delivery times at order placement so operations can set realistic customer ETAs?

**Answer in short:** A simple, leak-free linear model cuts average ETA error from **8.56 minutes** (predicting the average) to **4.80 minutes** (a **44% improvement**). We recommend deploying it with ETA ranges and adding a buffer during **Heavy rain**.

## Data
`ds_delivery_times_v1.csv` contains **2,000 made-up food deliveries** across 5 city zones (`Old City`, `Riverside`, `Tech Park`, `Airport Road`, `University`) with 9 columns: order time, zone, distance (km), weather, traffic level (1-5), items, vehicle type, and actual `delivery_minutes`. Missing values (53 weather, 40 traffic) are filled strictly inside the scikit-learn pipeline.

## Run it
1. Open `Task_3_Delivery_Time_Prediction_Ritesh.ipynb` (or `Task_6_Explaining_Model_and_Errors_Ritesh.ipynb`) in Google Colab or Jupyter.
2. Place `ds_delivery_times_v1.csv` in the same folder (in Colab, upload it to the **Files** panel).
3. Run every cell from the top (**Runtime -> Run all**).

To run locally, install the required packages first:
```bash
pip install -r requirements.txt
```

## Results
| What | Result |
| :--- | :--- |
| Simple baseline (always predict training mean) | **8.56 min MAE** |
| **Linear Regression pipeline (with engineered features)** | **4.80 min MAE** |
| Random Forest pipeline (`n_estimators=200`) | 5.17 min MAE |

- **Slides (5-slide PDF deck):** `Task_7_Delivery_Time_Report_Ritesh.pdf`
- **One-page summary:** Included in this README.

## Limits
- Made-up practice dataset without restaurant prep time, rider experience, or live road-closure feeds.
- Errors are much higher in **Heavy rain (10.21 min MAE, 28 deliveries)** and **Old City (7.78 min MAE, 74 deliveries)**.
- **Do not use this model to penalize, fine, or fire delivery riders** for late deliveries, since 10-25 minute misses largely come from weather and narrow-road traffic outside a rider's control.

## Files
| File | What it is |
| :--- | :--- |
| `README.md` | Project overview, instructions, results, and limits |
| `requirements.txt` | Python packages needed to rerun the notebook |
| `Task_7_Delivery_Time_Report_Ritesh.pdf` | 5-slide manager-ready PDF deck |
| `Task_6_Explaining_Model_and_Errors_Ritesh.ipynb` | Full modelling, explainability (SHAP), and error audit notebook |
| `ds_delivery_times_v1.csv` | Made-up practice dataset (2,000 rows) |
