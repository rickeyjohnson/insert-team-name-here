# Evaluation Results & Error-Pattern Report

**Owners:** Dakarai Lanes (results write-up) & Premajyoti Gammon (error-pattern review) · **Build plan:** 4.2, 4.5 · **Spec:** [`PROJECT_SPEC.md`](PROJECT_SPEC.md) §11

All Checkpoint 3 experiments use the leak-free, group-aware stratified 70 / 15 / 15 split (`seed=365`, `data/metadata/splits.csv`): **564 train / 124 val / 127 test** crops across **589 unique TACO source photos** (`815` usable crops after `clean.py` excluded `215` crops with short side `< 128 px`).

---

## 1. Validation Model Comparison (`n = 124`, seed 365)

Every candidate model used the same two-stage training recipe (`train.py`: Stage 1 classifier head only for 3 epochs @ `lr=1e-3`, Stage 2 all layers fine-tuned with cosine decay @ `lr=1e-4` up to 15 epochs, early stopping patience 5 on val macro F1, class-weighted cross-entropy, train-only augmentation). Selection rule: **highest validation macro F1**, ties broken by lower CPU ms/image.

| ID | Model / Approach | Params (M) | Best Epoch | Val Acc | Val Macro F1 | Recycling Recall | Special Recall | Trash Recall | CPU ms/img |
|---|---|---|---|---|---|---|---|---|---|
| **E0** | Majority class (always `recycling`) | 0.00 | — | 47.6% | 0.215 | 1.000 | 0.000 | 0.000 | — |
| **E2** | **MobileNetV3-Large, class-weighted (Selected)** | **4.21** | **1** | **76.6%** | **0.745** | **0.831** | **0.733** | **0.700** | **37.7** |
| **E4** | MobileNetV3-Large + `WeightedRandomSampler` | 4.21 | 2 | 75.8% | 0.708 | 0.814 | 0.667 | 0.720 | 30.0 |
| **E5** | MobileNetV3-Small, class-weighted | 1.52 | 2 | 71.0% | 0.666 | 0.814 | 0.600 | 0.620 | 14.8 |
| **E6** | EfficientNet-B0, class-weighted | 4.01 | 4 | 71.8% | 0.657 | 0.915 | 0.600 | 0.520 | 44.0 |

**Why E2 won:** `MobileNetV3-Large` with class-weighted cross-entropy (`E2`) achieved the highest validation macro F1 (**0.745**) and the strongest special-handling recall (**0.733**, 11/15) while running at **37.7 ms/image** on CPU (~26 images/sec). Adding `WeightedRandomSampler` (`E4`) lowered validation macro F1 (`0.708`) because oversampling the 56 special-handling training crops caused extra false positives on `trash` (9 trash items misclassified as special handling on val, vs. 4 in `E2`). `MobileNetV3-Small` (`E5`) was fastest (`14.8 ms/img`) but lost 7.9 macro F1 points; `EfficientNet-B0` (`E6`) over-predicted `recycling` (`0.915` recall) at the expense of `trash` (`0.520` recall) and ran slower (`44.0 ms/img`).

---

## 2. Held-Out Test Evaluation (`n = 127`, scored once)

`E2` was evaluated **once** on the locked test split (`results/metrics/cp3_test.json`) alongside the majority-class baseline (`results/metrics/baseline_test.json`).

### 2.1 Overall & Target Check

| Measure | Target | Baseline (`E0`) | `E2` Test (`seed=365`) | Status |
|---|---|---|---|---|
| Test Macro F1 | ≥ 0.70 & > baseline | 0.212 | **0.611** | Beats baseline (+0.399); **missed 0.70 by 0.089** |
| Test Accuracy | ≥ 0.80 (ideal) | 46.5% | **65.4%** | +18.9 pts over baseline; missed ideal 0.80 |
| `recycling` recall (`n=59`) | ≥ 0.70 (ideal) | 1.000 | **0.848** (50/59) | Met (precision 0.676, F1 0.752) |
| `special_handling` recall (`n=18`) | ≥ 0.70 (ideal) | 0.000 | **0.500** (9/18) | Missed by 0.20 (precision 0.563, F1 0.529) |
| `trash` recall (`n=50`) | ≥ 0.70 (ideal) | 0.000 | **0.480** (24/50) | Missed by 0.22 (precision 0.649, F1 0.552) |
| Campus demo photos | ≥ 9 / 10 | — | 3 / 3 recycling tested | Remaining trash & special-handling photos pending |

### 2.2 What Changed From Checkpoint 1 (`E1` → `E2`)

In Checkpoint 1 (`E1`, single-stage fine-tune, `seed=42`), the model scored **0.77 val / 0.65 test macro F1** (`67.8%` test accuracy). An audit before Checkpoint 3 uncovered that `E1`'s split grouped by *crop* rather than *source photo*, allowing **37 of 123 test crops** to share a background photo with training crops. Fixing `clean.py` (`photo_group_id`) eliminated cross-split photo leakage (`589` photo groups, zero overlap) and shifted to the stricter two-stage `E2` training run on `seed=365`.

### 2.3 Held-Out Test Confusion Matrix (`E2`, `n = 127`)

Rows = true label, columns = predicted label:

| True \ Predicted | `recycling` | `special_handling` | `trash` | Support |
|---|---|---|---|---|
| **`recycling`** | **50** | 0 | 9 | 59 |
| **`special_handling`** | 5 | **9** | 4 | 18 |
| **`trash`** | 19 | 7 | **24** | 50 |

---

## 3. Error-Pattern Analysis (`results/errors/cp3_E2_test_errors.csv`)

`E2` made **44 mistakes** out of 127 test crops (`34.6%` error rate). All 815 Checkpoint 3 crops came from TACO (`source=taco`, `lighting=bright`, `background=cluttered`).

### 3.1 Mistakes by Confused Class Pair

| True → Predicted | Count | Share of Errors | Dominant Items |
|---|---|---|---|
| **`trash` → `recycling`** | **19** | **43.2%** | `other plastic wrapper` (5), `plastic film` (5), `disposable plastic cup` (3), `crisp packet` (1), `paper cup` (1), `aluminium blister pack` (1), `foam food container` (1), `plastic straw` (1), `plastic utensils` (1) |
| **`recycling` → `trash`** | **9** | **20.5%** | `paper bag` (4), `other carton` (2), `corrugated carton` (1), `food can` (1), `other plastic bottle` (1) |
| **`trash` → `special_handling`** | **7** | **15.9%** | `plastic film` (**7 of 7**) |
| **`special_handling` → `recycling`** | **5** | **11.4%** | `broken glass` (**5 of 5**, all from `taco_img_598`) |
| **`special_handling` → `trash`** | **4** | **9.1%** | `broken glass` (3, from `taco_img_598`), `single-use carrier bag` (1) |

### 3.2 Key Failure Modes & Guardrail Effect

1. **Single-photo concentration in `special_handling` (`taco_img_598`):** Because `splits.py` keeps all crops of one source photo together, **9 of 18** special-handling test crops came from a single broken-glass photo (`taco_img_598`). The model got **1 of 9** on that photo, whereas on the other 9 special-handling test crops it scored **8 of 9** (missing only one `single-use carrier bag`).
2. **`plastic film` (`trash`) vs. `single-use carrier bag` (`special_handling`):** Every single `trash → special_handling` mistake (`7/7`) was `plastic film`. Visually, crumpled clear or thin plastic film looks almost identical to thin retail carrier bags.
3. **Clear/glossy single-use plastics (`trash → recycling`, 19 errors):** Disposable plastic cups, wrappers, and crisp packets share specular highlights and cylindrical/rectangular shapes with PET bottles and cartons, especially when weathered or photographed outdoors on cluttered ground.
4. **Fast overfitting on small data:** `E2` peaked at **Stage-2 epoch 1** (`val macro F1 = 0.745`, then declined to `0.60–0.70` by epochs 2–6 as training loss fell from `0.489` to `0.171`), and the `0.745 → 0.611` val-to-test drop reflects both overfitting on `564` training crops and variance in a `124`-crop validation set.
5. **Low-confidence guardrail (`confidence < 0.60`):** Flagging predictions below `0.60` catches **11 of 44 errors (25%)** across the test set (`19` total low-confidence predictions: `11` wrong, `8` right) and lifts accuracy on confident predictions (`n = 108`) from **65.4% to 69.4%**, routing uncertain items safely to campus bin signage or Facilities Services.
