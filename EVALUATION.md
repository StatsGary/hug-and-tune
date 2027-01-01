# How we evaluate

Every notebook in this repo follows the same evaluation rules, so that a result in one notebook means the same thing as a result in another. This page is the short version; each notebook explains its own metrics from scratch, and each model card carries the full numbers.

## The goal

Each notebook tries to beat **the best model already on the Hugging Face Hub** for its task, not just the model it started from. Every Hub model that could reasonably be run is run, on the same data, in the same notebook. If we do not beat the best one, the card says so.

## Data

- **Public or generated data only.** No private or patient data, in any notebook.
- **Held-out test data, used once.** Training, validation and test are split before anything is trained. Checkpoints, thresholds and settings are chosen on validation; the test set is scored once, at the end.
- **A leakage audit.** Each notebook checks for the ways its data can leak: duplicate or near-duplicate items across splits (by hash, title or embedding similarity), shared people, speakers, photos or documents, and, for anything that predicts the future, a split in time.
- **Licences checked** before a model is published; a model inherits any share-alike terms of its data.

## Metrics

- **Written from scratch and unit-tested** on small cases worked out by hand.
- **Cross-checked against a reference library** (scikit-learn, torchmetrics, pycocotools, jiwer, seqeval and others) before they are trusted.
- **Checked for traps:** infinite or undefined values (a flat image has infinite PSNR), reference models scored with their own pre-processing and output conventions (padding, keypoint order), and published reference scores compared with what we measure.

## Comparisons

- **Baselines that need no model** (copy yesterday, predict the majority, the district median, an ellipse) show how hard the task really is.
- **The same inputs for every system:** the same test items, the same prompts and seeds for generative models, the same fine-tuning recipe when several base models are compared.
- **95% bootstrap confidence intervals** on every headline number, resampling the test items.
- **Paired bootstrap differences** between our model and each reference on the same items. A difference counts only when its interval excludes zero; otherwise it is reported as "not clearly different".
- **Error analysis:** where the model fails (by class, length, distance, price band, month), not just the average.

## Publishing

- Publishing is behind a `PUSH` flag that is off by default. The Hugging Face token is read only from Colab Secrets, inside the publish cell.
- **The model card is generated from the measured numbers**, whichever way the comparison went, and checked against the saved metrics before upload.
- **The published copy is verified:** it is downloaded back from the Hub and must reproduce the notebook's predictions.

## Reading a result

- "Beats" means the paired difference on the headline metric is clearly in our favour.
- "Narrowly" means the interval only just excludes zero.
- A null result (no measurable gain) is still published and reported as one; notebook 30 is an example.
