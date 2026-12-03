# Team Contributions Summary

**Build plan:** 5.5 · **Repository:** `github.com/rickeyjohnson/insert-team-name-here`

| Member | Role | Core Responsibilities & Artifacts |
|---|---|---|
| **Dakarai Lanes** | Project Lead & Model Developer | Built PyTorch dataset/transforms (`src/recycle_coach/dataset.py`), two-stage fine-tuning pipeline (`train.py`), production prediction & Grad-CAM API (`predict.py`), Checkpoint 3 model comparison harness (`experiments.py`, `scripts/run_cp3_experiments.py`, `notebooks/02_cp3_experiments.ipynb`), and Colab GPU runs (`models/mobilenetv3_best.pt`, `results/metrics/cp3_*`). |
| **Rickey Johnson** | Data Engineer & Validation Analyst | Set up repository scaffolding & shared configuration (`config.py`), implemented cleaning/hashing/deduplication (`clean.py`) and leak-free grouped `StratifiedGroupKFold` splits (`splits.py`), fixed photo-level grouping leakage between CP1 and CP3, built majority-class baseline (`baseline.py`) and metrics/confusion/error-table pipeline (`metrics.py`), and authored unit tests (`tests/`). |
| **John Sampson** | Data Acquisition & Labeling Lead | Created TACO download, EPA category mapping (41 mapped, 19 excluded), and bounding-box cropping pipeline (`ingest.py`), authored the EPA-aligned labeling rules & edge-case guide (`docs/LABEL_GUIDE.md`), coordinated team data collection, and integrated the modular Python package structure. |
| **Amaka Okoro** | Demo & Evaluation Lead | Built the interactive Streamlit web application (`app/app.py`) with upload/camera capture, probability breakdown, low-confidence Facilities warning, and Grad-CAM display; reviewed the label guide; ran initial end-to-end app tests on new campus recycling photos; and led final presentation design. |
| **Premajyoti Gammon** | Quality Review & Documentation | Authored dataset transparency and licensing documentation (`docs/DATA_CARD.md`, `docs/SOURCE_LOG.md`), managed blind second-label review workflow (`reviews.csv`), and synthesized test error patterns and failure modes (`docs/RESULTS.md`). |
