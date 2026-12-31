# Handwritten Prescription Recognition to Drug-Interaction Alerts
Quantifying error propagation and evaluating uncertainty-based abstention for medication safety.

Research prototype. Not a medical device, and no clinical claims are made.

## Question
When a handwritten drug name is misread, how often does that change the drug-interaction alerts a
prescription triggers, and can a system that refuses to answer when unsure (abstains) reduce the harm?

## Research questions
1. RQ1: How do word-recognition errors become missed and false interaction alerts?
2. RQ2: Which confidence signals detect the errors that matter, and how well calibrated are they?
3. RQ3: Does abstention reduce missed alerts, compared with no abstention and random abstention?
4. RQ4: Do the answers hold under image degradation and for unseen drugs?

## Scope
- Stage 3 only: recognition of cropped handwritten medicine words (75 brand classes, 16 generic drugs).
- Prescriptions are synthetic: distinct drugs are composed from test word images, 30% of them with at
  least one alert. Ground truth for alerts is DDInter 2.0 at generic level.
- Alert policies: "major", "major_moderate", and "all" (Major, Moderate, Minor and Unknown severity).
- Not covered (future work): text detection and medicine-region classification on full pages, doses,
  patient factors.

## Data
- BD Doctor's Handwritten Prescription (68 classes used) and a 7-word subset of RxHandBD
  (voltalin, emistat, anadol, ketorolac, omeprazole, ceftriaxone, meropenem).
- Final splits: Train 2,793 / Validation 682 / Test 690. Held-out unseen drugs: ketoconazole and
  clonazepam (547 images, never trained on). Details in `DATA.md` and `data_audit.md`.
- Images, model weights and DDInter files are not included. Download them from the sources in `DATA.md`
  and respect their licences.

## Model
ConvNeXt-Tiny (ImageNet-pretrained), 5 seeds (42, 1, 2, 3, 4), AdamW, label smoothing 0.1,
early stopping on validation macro-F1. Final system: 5-model ensemble with temperature scaling
(T = 0.5, fit on validation only). Abstention threshold chosen on validation only (target 1% error).

## Main results (test split, 690 words, 28 wrong-drug words for the ensemble)
- Ensemble: generic accuracy 0.959 [0.945, 0.972], brand accuracy 0.926 [0.906, 0.943].
  Single seeds: generic 0.942 to 0.950. The ensemble gain is consistent but not statistically
  significant (smallest Holm-corrected p = 0.113).
- Calibration: temperature scaling cuts ECE from 0.181 to 0.012 on test (0.142 to 0.011 on validation).
- Abstention (word-level rate 6.2%) catches 71% of wrong-drug words; error among answered words 1.2%.
  Over 5 single-model seeds it catches 75% +- 10% (range 66% to 87%).
- Missed alerts, all severities, 6 drugs: 5.8% without abstention, 5.1% with random abstention,
  1.6% with confidence abstention. Reduction vs none 4.2 points (95% CI 1.9 to 7.7),
  vs random 3.5 points (1.4 to 6.5). 4 drugs: 4.3 points (1.6 to 8.2).
- Major + Moderate: smaller and less certain. 6 drugs: 1.9 points (0.1 to 4.4). 4 drugs: 1.9 points
  (0.0 to 5.5), and the gain over random includes 0.
- Confidence abstention beats random abstention in 5 of 5 single-model seeds in all four settings.
- Cost analysis (illustrative weights, no pharmacist): abstention lowers expected cost in 11 of 12
  weight sets for "all"/6 drugs. For "major_moderate"/4 drugs the best choice was no abstention.
- Unseen drugs: AUROC 0.945 for telling unseen from seen words, but 31% (tau 1%) to 17% (tau 0.5%)
  of unseen words are still answered, and each of those is a wrong drug.
- Robustness (threshold fixed from clean validation): contrast and JPEG changes have small effects.
  Blur is the weak point: error 5.1% / 17.7% / 40.3% at levels 1 / 2 / 3, error among answered words
  1.6% / 3.3% / 7.3% against the 1% target.
- The Major-only policy cannot be tested: one reachable Major pair (diclofenac + ketorolac) and
  ketorolac has 3 test images.
- Sanity check: with shuffled training labels, validation macro-F1 stays at chance (0.000 to 0.010).
- All tables are in `results/`.

## Limitations
- Only stage 3 (word recognition) is measured. Real prescriptions need detection and region
  classification first.
- Label noise in the test split: 2 of the 8 confident wrong-drug predictions were label errors.
  Main results use the original labels. Excluding those 2 images, wrong-drug words fall from 28 to 26,
  the share caught by abstention rises from 71% to 77%, and AUROC rises from 0.944 to 0.974.
- The test split was not used for training or tuning, but it was inspected for error analysis.
- The 7 RxHandBD classes come from a different source than the 68 BD classes, so the model may use
  image style. Ketorolac and anadol have only 3 test images each.
- No writer IDs, so writer-level leakage cannot be excluded.
- Brand-to-generic mapping checked on public sites only, not by a pharmacist.
- Small test set, so intervals are wide. Synthetic prescriptions, not real ones.
- "No record" in DDInter does not mean safe, and "Unknown" severity is an interaction without a level.
- Only 2 drugs are held out, so the unseen-drug result is exploratory.
The DDInter 2.0 files used here (eight ATC-category files from ddinter2.scbdd.com, downloaded December 2026) contain 222,383 rows, 160,235 unique drug pairs and 1,939 drugs, fewer than the totals reported in the DDInter 2.0 paper (2,310 drugs, 302,516 records). Some true interactions may therefore be missing, and "No record" does not mean no interaction.

## Repository layout
`notebooks/` (02 to 06, run in order), `results/` (CSV tables), `splits/` (drug lexicon, DDI pair
table, RxHandBD subset split), `DATA.md`, `data_audit.md`, `requirements.txt`.

## Reproduce
1. Install: `pip install -r requirements.txt` (Kaggle, Python 3.13, T4 GPU).
2. Get the data (see `DATA.md`), then run the notebooks in order:
   `02_splits_heldout` -> `03_baseline_resnet18` -> `04_pipeline_ddi_engine`
   -> `05_combined_training` -> `06_pipeline_propagation`.
3. Seeds: 42, 1, 2, 3, 4. Nothing is tuned on the test split.

## Author
Muhammad Ahmad, UET Taxila. Licence: MIT. Citation: to be added after the preprint is posted.
