# Data Management

1. Authenticate with the Kaggle CLI (`pip install kaggle` and place your API token under `~/.kaggle/kaggle.json`).
2. Download the dataset archive:

   ```bash
   kaggle datasets download kundanbedmutha/healthcare-symptomsdisease-classification-dataset -p data/raw
   unzip data/raw/healthcare-symptomsdisease-classification-dataset.zip -d data/raw
   ```

3. Confirm that `data/raw/Healthcare.csv` exists (≈25k rows, 6 columns).
4. Keep derived artifacts under `data/processed/`. Use semantic filenames like `split_train.parquet`, `split_valid.parquet`, etc.
5. Never commit raw or processed patient-like data. `.gitignore` is configured to omit these directories.
