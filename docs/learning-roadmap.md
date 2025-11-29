# Healthcare Symptoms ML – Learning Roadmap

This document keeps the focus on machine learning concepts—not just code—while you build models on the Kaggle Healthcare Symptoms–Disease Classification dataset. Use it as a study plan and journal as you iterate.

## A. Classic Tabular ML → MLPs + Embeddings

**Goal:** Predict `Disease` from demographic fields and engineered symptom indicators.

### Concepts to focus on

- Label encoding for multi-class targets (0–29 disease ids).
- One-hot vs. embedding representations for low-cardinality categories (e.g., `Gender`).
- MLP architectures, activation functions, regularization, and interpretation via weight matrices.
- Multi-class losses (cross entropy) and metrics (macro/micro F1, per-class recall).

### Practice outline

1. **Basic tabular baseline**
   - Encode `Disease` → integers.
   - One-hot encode `Gender`; keep `Age`, `Symptom_Count` as numeric.
   - Train logistic regression or a shallow MLP; inspect confusion matrix.
2. **Deeper MLP**
   - Try 2–3 hidden layers with dropout/batch-norm.
   - Compare training/validation curves; note where overfitting appears.
3. **Embeddings for categorical features**
   - Replace `Gender` one-hot with an embedding lookup.
   - (Optional) Build embeddings for subsets of symptoms if using grouped indicators.
4. **Reflection**
   - Which diseases confuse each other? What features separate them? Document learnings per iteration.

## B. Symptom Text → Embeddings + Mini Transformer

**Goal:** Treat the comma-separated symptoms as textual/sequential data.

### Representation options

1. **Bag-of-words / multi-hot**
   - Tokenize symptoms, curate vocabulary (≈200–500 tokens).
   - Represent each patient with a sparse multi-hot vector and feed to an MLP.
2. **Learned symptom embeddings**
   - Map each symptom token to an embedding vector.
   - Aggregate embeddings per patient (mean/sum) before classification.
3. **Sequence model / tiny transformer**
   - Order symptoms as a sequence.
   - Use token + positional embeddings, then a 1–2 layer transformer encoder and classification head.

### Concepts + questions

- How embedding matrices function as parameterized lookup tables.
- Attention vs. pooled representations: when does sequence order matter?
- Comparing expressiveness, compute cost, and data requirements of each approach.

### Suggested experiments

- Start with multi-hot baseline → embeddings → transformer, keeping other inputs constant.
- Track metrics and training stability; note which method best handles overlapping symptom sets.

## C. "Clinical Decision Support Lite" – Use-case Thinking

**Goal:** Move beyond leaderboard metrics and reason about decision support.

### Ideas to explore

1. **Uncertainty-aware outputs**
   - Return top-k diseases with probabilities.
   - Flag high-entropy predictions for human review.
2. **Explainability**
   - Use permutation importance or SHAP to list globally important symptoms.
   - Provide patient-level explanations: which symptoms pushed the model toward a diagnosis?
3. **Information gain heuristics**
   - Simulate asking about missing symptoms; measure how each potential answer sharpens the prediction.

### Concepts reinforced

- Calibration, entropy/uncertainty, and their operational meaning.
- How embeddings/MLPs translate to explainable features.
- Designing model behavior that supports clinical workflows instead of raw accuracy.

## D. Recommended First Project: Symptom-Based Classifier with Embeddings

**Objective:** Build an end-to-end model using demographic inputs plus symptom embeddings to predict the 30 diseases.

### Step 1 – Data prep

- Load `Healthcare.csv`, drop `Patient_ID`.
- Split into train/validation/test (70/15/15).
- Encode:
   - `Gender` → ids (0,1,2).
   - `Disease` → ids (0–29).
- Build a symptom vocabulary by splitting, normalizing, and indexing each unique symptom.

### Step 2 – Multi-hot baseline MLP

- Create multi-hot symptom vectors per patient; concatenate with normalized `Age`, `Symptom_Count`, and `Gender` encoding.
- Train a 2–3 layer MLP.
- Evaluate accuracy, macro/micro F1, per-class recall, confusion matrix.

### Step 3 – Swap in symptom embeddings

- Replace multi-hot vectors with symptom id lists.
- Learn an embedding matrix and aggregate per patient (mean/sum).
- Add `Gender` embeddings if desired; concatenate with numeric features and feed to the same MLP.
- Compare performance, convergence speed, and qualitative behavior with the multi-hot baseline.

### Step 4 – Light analysis / visualization

- Visualize learned symptom or disease embeddings via t-SNE/UMAP.
- Ask: do respiratory symptoms cluster together? Which diseases share embedding neighborhoods?

Use this project as a sandbox to journal insights about feature design, model choices, and evaluation—then branch into the more advanced ideas in sections A–C.
