# RetinaReach
Diabetic retinopathy screening aid for rural camps. A research prototype, **not a medical device**.

## Features
Fundus upload with quality checks, five-class model interface, consented camp records (search, filter, edit, delete, CSV export), analytics, PDF reports.
No model is included: predictions stay off until you train one.

## Screenshots
Add your own here after running the app.

## Structure
`app.py` home, `pages/` screens, `src/` logic, `scripts/` training and checks, `notebooks/`, `data/`, `models/`.

## Windows setup (Python 3.10)
```
py -3.10 -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
python scripts\init_db.py
streamlit run app.py
```

## Dataset and training
Place the original images in any folder and set `DR_DATASET_DIR` in `.env`. Then:
```
python scripts\check_dataset.py
python scripts\train_model.py
```
The first run downloads ImageNet weights. TensorFlow on native Windows uses the CPU only, so full training can take many hours; use WSL2 or a free GPU notebook for speed.
Outputs in `models/`: `retinareach.keras`, `retinareach.json` (required), `metrics.json`, `history.json`, `test_predictions.csv`.

## GitHub
```
git init
git add .
git commit -m "RetinaReach"
git branch -M main
git remote add origin https://github.com/YOUR_NAME/retinareach.git
git push -u origin main
```

## Streamlit Community Cloud
Push to GitHub, create an app at share.streamlit.io, choose `app.py`, and pick Python 3.10 under Advanced settings.
It runs in model-not-configured mode. The CSV is gitignored, so the dataset chart shows a notice; check the dataset's terms before publishing it.
The app has no login and cloud storage is temporary and shared by all visitors: **never enter real patient data in a public deployment**.

### Hosting a model later
Host the `.keras` and `.json` files (for example in a GitHub Release), download them into `models/` at startup, and check the dataset terms first.

## Troubleshooting
- TensorFlow install fails: confirm 64-bit Python 3.10.
- Long path errors: enable Windows long paths.
- Images not found: check `DR_DATASET_DIR` and restart the app.

## Medical disclaimer
Not a diagnosis. A qualified eye-care professional must review results. A low-risk prediction does not rule out retinopathy.

## Attribution
Labels: appear to be Kaggle "Diabetic Retinopathy Detection" (EyePACS). No photographs are bundled. To show some on the home page, add openly licensed
images to `assets/images/` and their source and licence to `assets/images/CREDITS.txt`. The logo was made for this project.
