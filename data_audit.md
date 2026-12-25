# Data Audit: BD Handwritten Prescription Word Dataset

## Dataset
- 4,680 word images, 78 brand classes (60 images each), 15 generic names.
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
   Training or Validation image (47 and 12 removed).
   Pairs at distance 3-4 were kept.
4. **Final splits (frozen, `final_v2_*`):** Training 2,947 / Validation 697 / Testing 703.
   All 78 classes appear in all splits.

## Class balance
- Smallest classes: Training 22 (Baclon), Validation 2 (Baclon, Maxima), Testing 4 (Progut).
- Per-class validation scores are unreliable; use macro-F1 and generic-level results.

## Image properties
- Width 25-1,298 px, height 12-306 px, median aspect ratio 3.0 (range 1.2-12.5).
- Medians are similar across splits.
- Preprocessing plan: keep aspect ratio, resize height to 64, pad to 192 wide
  (224x224 white padding for the ResNet baseline).

## Visual inspection (all 78 classes, 5 images each)
- No wrong labels or blank images found.
- Typed-font samples: Axodin, Azyth, Disopan, Flugal, Telfast.
- Pixelated or low-resolution: Az, Telfast, Filmet, Dancel, Omastin, Ketozol.
- Extra text, marks or cropping: Exium (dose "20"), Montair ("Tb."), Napa Extend (two words),
  Progut, Fixal, Monas (stray lines), Flamyd, Tridosil (cropped).

## Label check
- 200 random Training images checked by hand: 0 incorrect labels found
  (95% upper bound about 1.5%).

## Limitations
- No writer or prescription IDs, so writer-level leakage cannot be excluded.
- Near-duplicates within a split, and cross-split pairs at distance 3-4, remain.
- Some classes contain typed or low-quality samples.
- Brand-to-generic mapping: 18 drugs verified so far (see drug_lexicon.csv); not pharmacist-reviewed.
- RxHandBD has not been audited yet.
