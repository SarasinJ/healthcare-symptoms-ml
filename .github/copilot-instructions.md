# Copilot Instructions

## Project snapshot
- Mojo-first ML sandbox using the Kaggle Healthcare Symptoms–Disease Classification dataset (synthetic, 25k rows, 30 labels).
- Core modules live under `src/`: `data_loader.mojo` (CSV I/O + summary), `preprocess.mojo` (symptom tokenization, vocab, multi-hot), `model.mojo` (Python-backed classifiers), `train.mojo` (pipeline + metrics).
- `scripts/main.mojo` is the CLI entrypoint; `docs/learning-roadmap.md` explains the concept roadmap that guides feature work.

## Environment & dependencies
- Use Pixi to manage everything: `pixi install`, `pixi shell`, `pixi run ...`. Channels include `conda-forge` (Python libs) and Modular’s Mojo feed.
- Mojo binaries come from Modular; expect to call into Python via `from python import Python` for pandas/numpy/sklearn interop.
- Data artifacts (`data/raw/Healthcare.csv`, `data/processed/`) are git-ignored—never assume they exist in CI; provide fallbacks or clear errors.

## Typical workflow
1. Ensure `Healthcare.csv` resides at `data/raw/Healthcare.csv` (download via Kaggle CLI per `data/README.md`).
2. Launch environment with `pixi shell` and run `mojo scripts/main.mojo` (or `pixi run -- mojo scripts/main.mojo`).
3. Modify feature engineering in `src/preprocess.mojo`, models in `src/model.mojo`, or training logic in `src/train.mojo`—keep Mojo ↔ Python boundaries clear.
4. Document concept-focused learnings in `docs/learning-roadmap.md` when expanding scope.

## Conventions & patterns
- Relative paths: `resolve_csv_path` assumes scripts run from repo root; reuse it to avoid hard-coded data paths.
- Preprocessing returns pandas DataFrames; downstream functions expect Python objects—stay consistent rather than rewriting in pure Mojo unless necessary.
- Feature vectors are produced as numpy arrays (multi-hot). When adding embeddings/transformers, keep the interface (features, labels) compatible with `SymptomClassifier` or update it end-to-end.
- Tests currently stubbed (`tests/test_placeholder.mojo`). If you add logic, either extend Mojo tests or provide lightweight Python sanity checks and wire them into Pixi tasks.

## Validation & diagnostics
- No automated CI yet; after significant changes run: `pixi run -- mojo scripts/main.mojo` and capture metrics (macro/weighted F1, classification report) to ensure regressions are visible.
- For data/EDA work, notebooks live under `notebooks/`; don’t commit large outputs.

## Collaboration tips
- Keep README + `docs/learning-roadmap.md` synchronized with new learning objectives or architectural shifts.
- When adding new pipelines or scripts, expose them as Pixi tasks so future agents can run them reproducibly.
- Preserve the educational tone: emphasize insights (confusion cases, embedding behavior) alongside code changes.

Feedback welcome—tell us if any step is unclear or if more workflow details would help future agents.
