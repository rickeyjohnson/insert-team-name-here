# Speaker Notes & 7-Minute Run-of-Show

**Deck:** [`Smart_Recycling_Coach_Final.pptx`](Smart_Recycling_Coach_Final.pptx) (11 slides, speaker notes also embedded in PowerPoint Presenter View)
**Total target time:** ~7 minutes for 5 presenters (~1:15–1:45 per member, ~130–145 spoken words/min + ~50s live demo).

---

## Slide Assignment & Timing Overview

| Order | Presenter | Role | Slides | Time | Topic |
|---|---|---|---|---|---|
| **1** | **John Sampson** | Data Acquisition & Labeling Lead | Slides 1–3 | **~1:20** | Intro, Problem & Purpose, Data Curation (`815` clean crops) |
| **2** | **Rickey Johnson** | Data Engineer & Validation Analyst | Slides 4–5 | **~1:15** | Leak-Free Splits, Baseline (`E0`), Modular Pipeline & Tests |
| **3** | **Dakarai Lanes** | Project Lead & Model Developer | Slides 6–7 | **~1:25** | Transfer Learning (`MobileNetV3-Large`) & 5-Model Val Comparison |
| **4** | **Amaka Okoro** | Demo & Evaluation Lead | Slides 8–9 | **~1:45** | Held-Out Test Results (`n=127`) & **Live Streamlit Demo** |
| **5** | **Premajyoti Gammon** | Quality Review & Documentation | Slides 10–11 | **~1:15** | Error-Pattern Analysis, Limitations/Fixes & Team Wrap-Up |

> **Pre-talk setup tip:** Before starting, have a terminal or browser tab open with `streamlit run app/app.py` already running and 2–3 test images ready on Desktop (e.g., an aluminum can or bottle, a snack wrapper/cup, and an ambiguous/low-confidence item) so Slide 9 switches in under 3 seconds.

---

## Word-for-Word Short Speaking Notes

### 1. John Sampson — Slides 1–3 (~1:20)

- **Slide 1 (Title · ~0:15):**
  "Good morning everyone — we are team Insert Team Name Here, and our project is **Smart Recycling Coach**. A student or campus staff member uploads or snaps one photo of one item and gets an immediate sorting decision — Recycling, Trash, or Special Handling — with confidence and disposal guidance."

- **Slide 2 (Problem & Purpose · ~0:35):**
  "Why does this matter? On campus, inconsistent bin signage leads to guesswork. One greasy box or snack wrapper contaminates an entire recycling batch, while batteries or broken glass in standard bins create fire and injury hazards. Fixed keyword rules don't work because real waste is crushed, weathered, or unlabeled, so image classification fits naturally. We built a MobileNetV3 classifier in a Streamlit app with a safety-first rule: below 60% confidence — or for any special-handling item — it never guesses hazardous waste and instead directs users to bin signage or Campus Facilities."

- **Slide 3 (Data & Labeling · ~0:30):**
  "In `ingest.py`, we started from 1,500 TACO litter photos containing 4,784 labeled objects. Using EPA guidelines in our Label Guide, we mapped 41 categories into our three classes and excluded 19 ambiguous ones like loose bottle caps. After cropping with 10% padding, capping recycling and trash at 450 each, and running `clean.py` to strip EXIF metadata and drop 215 tiny crops under 128 pixels, we had **815 usable images** across 589 source photos: 392 recycling, 334 trash, and 89 special handling."

---

### 2. Rickey Johnson — Slides 4–5 (~1:15)

- **Slide 4 (Splits & Baseline · ~0:40):**
  "To evaluate honestly, we had to prevent data leakage. Multiple crops from one TACO photo share the same background — in fact, when we moved our code into the package, we caught a leak where 37 of 123 test crops shared a photo with training crops. I updated `clean.py` to group by source photo ID and perceptual hash (`pHash ≤ 6`), then used `StratifiedGroupKFold` with seed 365 to lock a leak-free **564 train / 124 val / 127 test** split. Next to it is our majority-class baseline (`E0`), which always predicts recycling. It scores **46.5% test accuracy** — which sounds okay on paper — but gets **0% recall** on Trash and Special Handling, for a **0.212 macro F1**. That's why macro F1 is our main metric."

- **Slide 5 (Modular Implementation · ~0:35):**
  "Rather than keeping logic trapped in a notebook, we built a modular Python package under `src/recycle_coach/`. Every stage — ingestion, cleaning, splitting, training, evaluation, and serving — reads shared constants from `config.py`, so class order and normalization never drift. We backed this with **42 passing `pytest` tests** and a one-shot test lock in our experiment script that refuses to score the test set twice."

---

### 3. Dakarai Lanes — Slides 6–7 (~1:25)

- **Slide 6 (AI/ML Method · ~0:40):**
  "With 564 training images, training a CNN from scratch overfits immediately, so we fine-tuned ImageNet-pretrained **MobileNetV3-Large**. With 4.21 million parameters, it runs in **38 milliseconds per image on a normal laptop CPU** — ideal for a live demo without a GPU. In `train.py`, we use train-only augmentation, class-weighted cross-entropy to counter the small special-handling class, and a two-stage schedule: 3 epochs training only the 3-class head at `1e-3`, then full fine-tuning at `1e-4` with cosine decay and early stopping on validation macro F1."

- **Slide 7 (Model Comparison · ~0:45):**
  "On the exact same seed-365 split, we compared baseline `E0` against four trained models on validation (`n=124`). **MobileNetV3-Large (`E2`) won at 0.745 macro F1** and **73.3% special-handling recall** at 37.7 ms per image. Adding `WeightedRandomSampler` oversampling (`E4`) dropped macro F1 to `0.708` because repeating those 56 special-handling crops caused extra false alarms on trash. MobileNetV3-Small (`E5`) was fastest at 15 ms but fell to `0.666`, and EfficientNet-B0 (`E6`) ran slower at 44 ms and hit `0.657`. So `E2` gave the best F1–latency trade-off."

---

### 4. Amaka Okoro — Slides 8–9 (~1:45)

- **Slide 8 (Held-Out Test Evaluation · ~0:35):**
  "Evaluating `E2` once on the locked 127-image test set: it reached **0.611 macro F1** and **65.4% accuracy**, beating the baseline's 0.212 by nearly **+0.40**, though 0.09 short of our 0.70 target. Recycling recall is strong at **85%**, while Special Handling and Trash are at **50%** and **48%**. Importantly, our 0.60 confidence guardrail catches **25% of all test mistakes** before a user sees a wrong bin, lifting accuracy on confident predictions to **69.4%**."

- **Slide 9 (Live Demonstration · ~1:10):**
  "Now let's switch to our live Streamlit app running locally on CPU with `models/mobilenetv3_best.pt`.
  *(Action: Run/show `streamlit run app/app.py`. Upload 2–3 items — e.g., a crushed can or bottle, a wrapper/cup, and/or an ambiguous item.)*
  As you see, uploading or snapping a photo gives an instant disposal card, all three class probabilities, and our **Grad-CAM attention heatmap** showing what part of the item MobileNetV3 focused on. And whenever confidence drops below 60%, it flags the top two guesses and points to Campus Facilities. In pre-demo checks on 3 new campus recycling photos, the app got **3 of 3** right, and `scripts/run_demo_test.py` is ready to log our full multi-class campus set."

---

### 5. Premajyoti Gammon — Slides 10–11 (~1:15)

- **Slide 10 (Error Analysis & Limitations · ~0:50):**
  "Inspecting all 44 test mistakes explains why we missed 0.70. First, **19 errors** are trash predicted as recycling — mostly glossy snack wrappers, plastic film, and disposable cups that visually resemble recyclable bottles. Second, **all 7 trash-to-special errors** are plastic film, which looks nearly identical to retail plastic bags. Third, because our grouped split keeps every crop of a photo together, **9 of 18 special-handling test crops came from a single broken-glass photo**, where the model got 1 of 9 — while scoring **8 of 9** on all other special-handling items! Combined with the domain gap between weathered outdoor TACO litter and clean indoor campus waste, our top improvements are collecting 125+ indoor team photos (especially batteries, electronics, and cups), clarifying the plastic-film boundary in our label guide, and completing the 15-photo campus test."

- **Slide 11 (Contributions & Wrap-Up · ~0:25):**
  "To wrap up, each teammate owned an end-to-end piece of the pipeline — from John's TACO ingestion and label guide, Rickey's leak-free splits and tests, Dakarai's model comparison and Grad-CAM API, Amaka's Streamlit demo, to my data card and error report. Overall, we delivered a **+0.40 macro F1 jump** over baseline, a **38 ms CPU live demo** with safety guardrails, and a fully reproducible repo. Thank you — we're happy to take questions!"
