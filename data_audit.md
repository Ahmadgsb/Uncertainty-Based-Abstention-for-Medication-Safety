# Data Audit: BD Handwritten Prescription Word Dataset and RxHandBD subset

## Dataset
- BD: 4,680 word images, 78 brand classes (60 images each), 15 generic names.
- Original splits: Training 3,120 / Validation 780 / Testing 780.

## Cleaning steps
1. **Exact duplicates (SHA-256):** 242 duplicate groups, 55 of them across splits.
   Kept the first copy (Training, then Validation, then Testing).
   Result: 2,947 / 744 / 715 (removed 173 / 36 / 65).
2. **Label conflicts:** 2 identical images carried different brand labels
   (Fexo vs Fenadin, Maxpro vs Sergel). Both pairs share the same generic
   (fexofenadine, esomeprazole), so generic-level evaluation is unaffected.
3. **Near-duplicates (perceptual hash):** 94 cross-split candidate pairs.
   Removed Validation/Testing images within Hamming distance <= 2 of a
   Training or Validation image (47 and 12 removed). Pairs at distance 3-4 were kept.
4. **Final splits (frozen, `final_v2_*`):** Training 2,947 / Validation 697 / Testing 703.
   All 78 classes appear in all splits.

## Class balance
- Smallest classes: Training 22 (Baclon), Validation 2 (Baclon, Maxima), Testing 4 (Progut).
- Per-class validation scores are unreliable; use macro-F1 and generic-level results.

## Image properties
- Width 25-1,298 px, height 12-306 px, median aspect ratio 3.0 (range 1.2-12.5).
- Medians are similar across splits.
- Preprocessing used: keep the aspect ratio, resize the longest side to 224, pad with white to 224x224.

## Visual inspection (all 78 classes, 5 images each)
- No wrong labels or blank images found.
- Typed-font samples: Axodin, Azyth, Disopan, Flugal, Telfast.
- Pixelated or low-resolution: Az, Telfast, Filmet, Dancel, Omastin, Ketozol.
- Extra text, marks or cropping: Exium (dose "20"), Montair ("Tb."), Napa Extend (two words),
  Progut, Fixal, Monas (stray lines), Flamyd, Tridosil (cropped).

## Label check
- 200 random Training images checked by hand: 0 incorrect labels found
  (95% upper bound about 1.5%).
- Later, in the Test split: 2 label errors found among 8 confident wrong-drug predictions
  (Fexo-labelled image reading "Nexcap"; Montene-labelled image reading "Becaid").
  So the Test split is noisier than the Training sample suggested, and the full rate is unknown.

## Step 2.4: Label harmonization
- `drug_lexicon.csv`: 88 brand words mapped to 18 generic drugs (DDInter names).
- Sources: BD dataset labels, labels that are already generic names, and web checks on Medex,
  ePharma and Square Pharma (Nexe, Voltalin, Emistat, Anadol). No pharmacist review.
- Vitamin B + Zinc brand: not in DDInter (kept in the dataset, no interaction lookup).
- Interactions are evaluated at generic level.

## Step 2.5: Splits
- Plain drug name (`DRUG`) created from `GENERIC_NAME`, so every form of a drug shares one name.
- Held-out (unseen) drugs, seed 42: ketoconazole (6 brands) and clonazepam (4 brands).
  10 brand classes, 547 images. Used only to test abstention; never used for training.
- Seen set: 68 brand classes. Train 2,574 / Validation 609 / Test 617.
- 5-fold stratified split (seed 42) on seen Train + Validation: 637, 637, 637, 636, 636 images.
- Files in `splits_heldout/`: seen_train, seen_val, seen_test, unseen_all, folds_5.
- Rule: nothing is tuned on the test split.

## RxHandBD subset
- 7 verified words (voltalin, emistat, anadol, ketorolac, omeprazole, ceftriaxone, meropenem).
- RxHandBD's official test split had almost none of these words, so images were pooled and
  re-split 60/20/20 (seed 42). Exact-duplicate check on these 7 words: 0.
- Combined set: 75 classes. Train 2,793 / Validation 682 / Test 690.

## Limitations
- No writer or prescription IDs in either dataset, so writer-level leakage cannot be excluded.
- Near-duplicates within a split, and cross-split pairs at distance 3-4, remain in BD.
- RxHandBD: only exact duplicates checked, on the 7 words used. No near-duplicate or label audit.
- The 7 RxHandBD classes come from a different source than the 68 BD classes, so the model may
  learn image style instead of handwriting. Per-class results for these 7 need care.
- Ketorolac and anadol have only 3 test images each. The only reachable Major interaction
  (diclofenac + ketorolac) cannot be tested reliably.
- Label noise in the Test split (see above). Main results use original labels, with a sensitivity
  analysis that excludes the 2 known label errors.
- Some classes contain typed or low-quality samples.
- Only 2 drugs are held out, so the unseen-drug result is exploratory.
- Brand-to-generic mapping: 18 drugs, not pharmacist-reviewed.
- DDInter "no record" does not mean "safe", and "Unknown" severity is an interaction without a level.
