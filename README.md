# SOC Alert Triage — SST10361 reproducibility repository

This repository accompanies the dissertation **Enhancing Security Operations Center Alert Triage Using Machine Learning and MITRE ATT&CK-Based Attack Classification**.

## Contents (flat upload: no folders)
- `Practical_SOC_Alert_Triage.ipynb` — original executed practical notebook, Phases 1–13.
- `configuration.json` — notebook-transcribed seeds, score weights, split settings and impact rubric. Not the original Drive-frozen JSON.
- `mapping_rules.json` — notebook-transcribed ATT&CK rule definitions; not the original Drive-frozen rulebook.
- `requirements.txt` — **proposed** exact dependency versions, **not verified** as the original Colab packages.
- `requirements.json` — package-pin provenance and completion instructions.
- `statistics.json` — recorded benchmark results and identified missing verification experiments.
- `SHA256SUMS.txt` — SHA-256 digests for included upload files (excluding the checksum file itself).

## Dataset and external assets
1. Obtain official UNSW-NB15 training/testing CSV partitions from https://research.unsw.edu.au/projects/unsw-nb15-dataset . Training has 175,341 rows; testing has 82,332.
2. The notebook downloads MITRE ATT&CK Enterprise STIX and uses version 20.1. Check the source and checksum used in the original study.
3. Original stored models, figures, data and frozen configs were archived to Google Drive in the researcher's experimental environment. They are **not distributed** with this code-only package. Respect data and reference licences.

## Reproduction instructions
1. Use Google Colab or equivalent with Python and the original project dataset permissions. First retrieve the original Colab runtime's package versions. The supplied `requirements.txt` is a proposed environment, not evidence of the versions used for the dissertation results.
2. In the **original experiment environment**, run `!python -m pip freeze > requirements.txt` in a Colab cell to record the historical versions. Confirm the output, replace the proposed `requirements.txt`, and revise `requirements.json` before claiming a verified release. If the original environment cannot be accessed, record that limitation instead.
3. In a separate fresh environment install versions using `python -m pip install -r requirements.txt` once verified. A proposed environment may behave differently.
4. The notebook expects Google Drive at `/content/drive` and uses `/content/drive/MyDrive/SST10361_SOC_Alert_Triage`. Open the notebook and check the Drive mount, permissions and folder paths in Phase 1.
5. Run Phase 2 to obtain source data and reference files, verify hashes and inspect schema. Do **not** use official test labels when selecting preprocessing, classifiers, calibration or priority weights.
6. Execute Phase 3 for group-aware fit, validation and calibration partitioning (development seed 42). Then run Phases 4–5 to train four models, choose Random Forest for binary detection and Decision Tree for multiclass classification, and calibrate the binary classifier.
7. Execute Phase 6 for evidence-qualified ATT&CK mapping (supported / tentative / unmapped). Check `mapping_rules.json` against the original frozen rulebook produced in the notebook.
8. Execute Phases 7–8 for hypothetical impact and priority configuration: `P = 0.30*C + 0.30*S + 0.20*M + 0.20*I`, high ≥ 0.75, medium ≥ 0.50, low < 0.50. Top-K budgets are 5%, 10%, 20%, with descending score and ascending record-ID ties. Export the **actual frozen artifacts** from the original Drive for a complete independent rerun.
9. Execute Phases 9–10 for official held-out test predictions, ranking and calibration results. Compare the recorded values in `statistics.json`.
10. Execute Phase 11 for tie sensitivity (seed 10361), weights, component ablation and predictor overlap, then Phases 12–13 for prototype checks and archival verification.
11. The dissertation separately reports further Steps 11.6, 11.7 and 11.8 (parameter sensitivity, paired bootstrap and independent tie/leakage verification). **Their code and outputs are absent from the supplied original notebook. Obtain and append those real experiment cells and outputs before claiming a complete reproduction of every thesis analysis.**
12. Verify SHA-256 integrity with `sha256sum -c SHA256SUMS.txt` on Linux/macOS or suitable tooling on Windows. Commit the source and files to GitHub. After verifying all missing evidence, create a versioned tag, e.g. `v1.0.0`, and cite its actual URL and commit hash in the dissertation Appendix.

## Expected headline results
- Official test 82,332 records; 56,199 candidate alerts.
- Binary Random Forest: 99.14% malicious recall and 30.43% false-positive rate.
- Multiclass Decision Tree: final test macro-F1 0.4898 (validation 0.6169).
- ATT&CK: 5 tentative and 0 supported mappings among 56,199 candidates (0.0089% tentative).
- Precision@5% weighted 99.395% vs severity-only 94.235%, representing 145 additional malicious records in the first 2,810 alerts.
- Non-overlap candidate queue: 56,199 − 7,570 = 48,629; this differs from 8,541 overlapping records across the *entire* official test set.
