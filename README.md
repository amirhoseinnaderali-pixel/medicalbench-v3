# MedicalBench v3

An exploratory research benchmark of publicly available medical-imaging models. It is **not validated for diagnosis, ruling out disease, treatment decisions, or clinical deployment**.

## Contents

- `notebooks/MedicalBench_v3.ipynb` — benchmark notebook. It expects internet access and substantial temporary storage (about 10 GB) to retrieve public datasets and model weights; downloads are checked against SHA-256 digests.
- `notebooks/MedicalBench_5_Kaggle.ipynb` — MedicalBench 5 Kaggle research notebook. It expects internet access and preferably a GPU; a full run needs about 15–20 GB of free storage and has not been tested end-to-end on Kaggle. Use only the specified public data; do not upload hospital images or identifiable records, and do not use results for clinical decisions.
- `results/full-run/` — supplied full-run metrics, predictions, per-task outputs, manifests, source references, status, and mask artifacts. See its `README.txt` for the original evaluation caveats.
- `results/train-only-demo/` — a separate 100-sample **training-only** demonstration. Its metrics are not test or generalization results and must not be compared with the full-run results.

The supplied result files are preserved as received. Model weights and source-image archives are not included. Dataset and model source URLs and pinned revisions are recorded in `results/full-run/sources.json` and `results/full-run/manifest.json`; check each source's license and terms before reuse.

## Important limitations

- Most reported comparisons use small, balanced subsets and are exploratory; some methods use a smaller comparison set.
- MURA labels indicate normal/abnormal, not specifically fracture. The knee subset comes from a different source.
- CT slices can share a scan series and adjacent context; results are not patient-level estimates.
- Pelvis and cervical-spine outputs are execution checks without compatible reference masks. The spine output uses one fold with uncertain spatial/window equivalence. These checks do not validate fracture diagnosis.
- Timing was measured on a shared CPU; memory figures are GPU-only. Public data may overlap model pretraining, training, or tuning.

The attached metrics and predictions are benchmark artifacts, not clinical evidence. Review the notebook and original run notes before interpreting or reusing any result.
