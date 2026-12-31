# DATA.md: Data sources, splits and results log

## Data sources
| Source | What it is | Version / DOI | Licence | Downloaded | SHA-256 |
|---|---|---|---|---|---|
| BD Doctor's Handwritten Prescription | 4,680 word crops, 78 brands, 15 generic names | Mendeley Data, DOI 10.17632/zjjtptvn6f.2 | [fill in] | [fill in] | [fill in] |
| RxHandBD (ML version) | 5,578 word crops, 4,463 train / 1,115 test | Mendeley Data, DOI 10.17632/dsb5r6vskg.3 | [fill in] | [fill in] | [fill in] |
| DDInter 2.0 | Drug-drug interactions, 8 ATC-category files (A, B, D, H, L, P, R, V) | ddinter2.scbdd.com | [fill in] | [fill in] | [fill in] |

- DDInter after merging: 160,235 unique pairs. Where a pair appears twice, the higher severity is kept.
  Severity counts: Moderate 96,675 / Unknown 29,813 / Major 26,914 / Minor 6,833.
  "Unknown" means an interaction is recorded without a severity level. "No record" means no entry.
- Interactions are evaluated at generic level, not brand level.

## Drug lexicon
- `drug_lexicon.csv`: 88 brand words mapped to 18 generic drugs. Unknown words return "UNKNOWN", never a guess.
- Sources: BD dataset generic labels, labels that are already generic names, and web checks on
  Medex, ePharma and Square Pharma (Nexe, Voltalin, Emistat, Anadol). No pharmacist review.
- Vitamin B + Zinc (Bicozin): not in DDInter, kept as a class with no interaction lookup.

## BD splits (frozen)
- Cleaned `final_v2_*`: Training 2,947 / Validation 697 / Testing 703, all 78 classes in every split.
  Cleaning: exact duplicates (SHA-256) removed, then near-duplicates (perceptual hash distance <= 2)
  removed from Validation and Testing. Details in `data_audit.md`.
- Held-out (unseen) drugs, seed 42: ketoconazole (6 brands) and clonazepam (4 brands),
  10 classes, 547 images. Never used for training.
- Seen set: 68 brand classes. Train 2,574 / Validation 609 / Test 617.
- 5-fold split (seed 42) on seen Train + Validation: 637, 637, 637, 636, 636 images.
- Files in `splits_heldout/`: seen_train, seen_val, seen_test, unseen_all, folds_5.
- Rule: never train on `unseen_all.csv`, and never tune anything on the test split.

## RxHandBD subset (added to the BD classes)
- 7 words added, only those verified or already generic names:
  voltalin (diclofenac), emistat (ondansetron), anadol (tramadol), ketorolac, omeprazole,
  ceftriaxone, meropenem.
- RxHandBD's official test split had almost none of these words, so the images were pooled and
  re-split 60/20/20 (seed 42). File: `rx_subset_split.csv`.
- Exact duplicates (SHA-256) among these 7 words: 0.
- Combined set: 75 classes (68 BD + 7 RxHandBD), 16 generics.
  Train 2,793 / Validation 682 / Test 690.
- Limitations: the 7 new classes come only from RxHandBD, so the model could use image style
  instead of handwriting. Ketorolac and anadol have only 3 test images each.
  No writer IDs, and no near-duplicate check on RxHandBD.

## Results log (validation split)
- ResNet-18 (ImageNet-pretrained), 68 classes, 5 seeds (42, 1, 2, 3, 4):
  brand acc 0.907, generic acc 0.930, macro-F1 0.897. Sample SD in `results/results_resnet18.csv`.
  Seed 42 values were entered by hand (rounded).
- ConvNeXt-Tiny, 68 classes, 5 seeds:
  brand acc 0.949 +- 0.004, generic acc 0.963 +- 0.006, macro-F1 0.946 +- 0.007.
  File: `results/results_convnext_tiny.csv`.
- ConvNeXt-Tiny, 75 classes (final model), 5 seeds:
  brand acc 0.957 +- 0.004, generic acc 0.970 +- 0.005, macro-F1 0.953 +- 0.004.
  File: `results/results_convnext75.csv`.
- 5-model ensemble, temperature scaling fit on validation only (T = 0.5):
  ECE 0.142 -> 0.011 (validation) and 0.181 -> 0.012 (test).

## Test split findings (75 classes, 690 images)
- Ensemble: 28 wrong-drug words (error 4.1%, generic accuracy 95.9%).
- Abstention threshold chosen on validation only (target 1% error), applied unchanged to test:
  word-level abstention 6.2%, 71% of wrong-drug words caught.
  The threshold did not fully carry over: at the 0.5% target, validation error was 0.5%, test error 1.0%.
- Error propagation (synthetic prescriptions, distinct drugs, 30% with an alert), all severities, 6 drugs:
  missed alerts 5.4% without abstention, 4.5% with random abstention at the same rate,
  1.2% with confidence abstention. Test words resampled: reduction 4.3 points (95% CI 1.8 to 6.5).
- Major + Moderate policy, 4 drugs: reduction 1.9 points, CI 0.0 to 5.1 (borderline).
- The Major-only policy cannot be tested: only one reachable Major pair (diclofenac + ketorolac)
  and ketorolac has 3 test images.
- Only stage 3 (word recognition) is measured so far. The text detector and region classifier
  need annotated full pages (roadmap step 2.8).

## Label noise found in the test split
- Of the 8 confident wrong-drug predictions that abstention missed, 2 are label errors:
  a Fexo-labelled image that reads "Nexcap" (esomeprazole), and a Montene-labelled image that
  reads "Becaid" (baclofen).
- Main results use the original labels. Sensitivity analysis excluding those 2 images:
  wrong-drug words 28 of 690 -> 26 of 688, caught by abstention 71% -> 77%, AUROC 0.944 -> 0.974.
- The 200-image check of the training split found 0 errors, so the full noise rate is unknown.

- Robustness (5-model ensemble, temperature and threshold fixed from clean validation; test images perturbed):
  contrast and JPEG compression have small effects (error 4-10%). Blur is the weak point:
  error 5.1% / 17.7% / 40.3% at levels 1 / 2 / 3, error among answered words 1.6% / 3.3% / 7.3%
  (target 1%), ECE 0.012 -> 0.074, AUROC 0.944 -> 0.854.
  Abstention rises with degradation (6.2% -> 56%) but the clean-image threshold does not stay safe
  under severe blur. File: results/robustness_cx75.csv.
  Environment: Kaggle, Python 3.13, GPU T4
  ddi_pairs_verified_drugs.csv is derived from DDInter 2.0 and is shared under CC BY-NC-SA 4.0.

  The DDInter 2.0 files used here (eight ATC-category files from ddinter2.scbdd.com, downloaded December 2026) contain 222,383 rows, 160,235 unique drug pairs and 1,939 drugs, fewer than the totals reported in the DDInter 2.0 paper (2,310 drugs, 302,516 records). Some true interactions may therefore be missing, and "No record" does not mean no interaction.
