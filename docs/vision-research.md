# Vision research

## The recognition problem

The current generic YOLOv8 detector can identify a bottle-shaped object. It cannot reliably establish PET material, distinguish all beverage containers, detect liquid content or prove that an object has physically passed into collection. Recognition and eligibility are deliberately separate.

## Exploratory camera observations

A laptop and smartphone camera were used for a live diagnostic experiment. Intact bottles were detected in selected scenes, while cans and crushed bottles were not reliably recognized. A non-container object also produced a false bottle detection. These observations motivate further research; they are not a benchmark or an accuracy estimate.

Camera diagnostics were isolated from the transaction and reward path. No real payments or physical deposits were validated.

## Proposed local dataset

The research identifies provisional visual categories for intact and crushed plastic bottles, beverage cans, glass bottles and other plastic items. Unknown and negative scenes should be represented; visual appearance alone cannot establish polymer composition. Category definitions and ground truth require review.

A future dataset workflow should support consented image collection, consistent annotations, physical-object identifiers, grouped train/validation/test splits to avoid leakage, negative examples, review of uncertain labels and documented dataset provenance. Public datasets may supplement local collection only after checking their licences and image rights.

## Next research milestone

Build a small, reproducible dataset workflow, establish quality checks, then compare suitable lightweight models using held-out data. Measure errors and resource use, and report limitations. The proposed dataset tooling, custom model training and material-validation study have not yet been completed.

Physical acceptance must remain independently validated before any real reward or public operation.
