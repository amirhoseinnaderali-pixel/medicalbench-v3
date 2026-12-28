MedicalBench 3 | research only
Open combined.csv for comparable methods within each task. Inspect status.json and errors.csv first.
original = unchanged, flip = mean of original and horizontally flipped probabilities, soft = equal model average.
For MRI, chest and generic fractures, weighted, temperature, adaptive and *_holdout share a smaller comparison set. Never rank these against full-size rows. Selection is exploratory.
MRI: balanced test subset, some augmented files. Chest: balanced test subset. Bone: FracAtlas test positives plus sampled negatives. Corrupt files skipped. No patient-level independence established.
MURA: single view per selected patient per body part from valid. 0 normal, 1 abnormal, not specifically fracture. Both weights use MURA. Knee: KL 0-4, balanced subset from a different source. 0 normal, 4 most severe.
CT: 0/1 any hemorrhage label, threshold 0.5. Slices share series and adjacent context; no patient-level estimate. Only raw classifier branch. 
Pelvis, cervical spine: execution checks only, no compatible reference masks. Hip radiographs are a domain shift. Spine uses one fold, preprocessed volumes and uncertain spatial/window equivalence. Neither validates fracture diagnosis.
Timing on shared CPU includes other workloads. Memory is GPU-only. Public data may overlap pretraining, training or tuning. No clinical deployment.
