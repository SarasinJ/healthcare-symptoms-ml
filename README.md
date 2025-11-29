# Healthcare Symptoms ML (Mojo)

This project explores the **Healthcare Symptoms–Disease Classification** dataset (synthetic, 25,000 rows, 30 diagnoses) with a Mojo-first workflow. Every record contains a `Patient_ID`, demographics (`Age`, `Gender`), a comma-delimited `Symptoms` string (3–7 entries), a `Symptom_Count`, and a single confirmed `Disease`. The dataset ships under a permissive public-domain license, making it ideal for experimentation.

## Real-world inspired learning scenarios

1. **Telehealth intake triage** – Convert symptom checklists provided via chat or IVR into likely diagnoses that can prioritize clinician callbacks and suggest urgency tiers.
2. **Clinic decision support sandbox** – Prototype a nurse-facing dashboard that aggregates symptoms, highlights red flags (e.g., neurological combos), and proposes follow-up questions before a doctor visit.
3. **Population-level symptom trend watch** – Aggregate symptom clusters in rolling windows to flag spikes (e.g., respiratory symptoms + fever) that hint at seasonal outbreaks and resource demands.
4. **Patient education copilots** – Turn a predicted diagnosis plus symptom patterns into tailored self-care recommendations and “next steps” checklists for chronic disease management programs.

These are learning scaffolds: the dataset is synthetic, so outputs are for educational use only.

## ML/AI concept roadmap

| Stage | Concept Focus | Practical Questions to Answer |
| --- | --- | --- |
| Data Hygiene | CSV parsing, schema validation, duplicate detection | Does the CSV stay stable? Are there missing or malformed symptom strings? |
| Representation | Symptom text tokenization, frequency-based encoding, multi-hot vectors, sentence embeddings | How do we turn comma-delimited text into numeric tensors Mojo can train on? |
| Modeling | Classical baselines (logistic regression, gradient boosted trees), lightweight neural nets | Which model families are easiest to express from scratch in Mojo today? |
| Evaluation | Stratified train/valid/test splits, macro/micro F1, per-class recall, calibration | Are we fair across infectious vs. chronic diseases despite class imbalance? |
| Deployment | Saved weights, Mojo module packaging, CLI/API wrappers | How do we expose the predictor to a telehealth or batch-trend workflow? |

## Mojo toolchain assumptions

- Install [Modular Mojo](https://developer.modular.com) locally (nightly or stable).
- Configure a virtual environment or conda environment that also provides Python interop packages (e.g., `pandas`, `scikit-learn`) so Mojo can borrow existing data tooling.
- Export `MODULAR_HOME` and add `mojo` to your shell `PATH`.

Example environment bootstrap (macOS + zsh):

```bash
pip install kaggle pandas scikit-learn
export MODULAR_HOME="$HOME/.modular"
export PATH="$MODULAR_HOME/pkg/packages/mojo/bin:$PATH"
```

## Repository layout

```text
├── README.md
├── data
│   ├── README.md
│   ├── processed/
│   └── raw/
├── notebooks/
├── scripts
│   └── main.mojo
├── src
│   ├── data_loader.mojo
│   ├── model.mojo
│   ├── preprocess.mojo
│   └── train.mojo
├── tests
│   └── test_placeholder.mojo
└── .github
    └── copilot-instructions.md
```

## Working session checklist

1. Download `Healthcare.csv` with the Kaggle CLI (see `data/README.md`).
2. Run exploratory analysis in Python or Mojo notebooks to map symptom distributions.
3. Implement Mojo-native preprocessing utilities for token expansion and multi-hot encoding.
4. Train baseline classifiers (logistic regression, Naive Bayes) in Mojo while mirroring results in Python for validation.
5. Package an inference CLI via `scripts/main.mojo` that loads weights and prints top-N diagnoses.

## Next steps

- Flesh out the Mojo preprocessing primitives.
- Design experiments for each real-world scenario (triage, nurse console, population watch).
- Create `instructions.md` after finalizing the specific workflow (we will ask for clarification before drafting it).
- Review the detailed learning roadmap in `docs/learning-roadmap.md` to guide concept-focused study plans.
