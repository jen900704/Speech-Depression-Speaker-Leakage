# Who is Speaking or Who is Depressed? A Controlled Study of Speaker Leakage in Speech-Based Depression Detection

Research code for the Interspeech 2026 paper, pp. 2693–2698
([DOI](https://doi.org/10.21437/Interspeech.2026-1394),
[arXiv:2604.14354](https://arxiv.org/abs/2604.14354)).

The study asks whether speech-based depression detection models learn
depression-related acoustic cues or rely on speaker identity. It uses a
size-matched, speaker-overlap-controlled split of DAIC-WOZ:

- **Training Set A (speaker-independent):** no speaker overlap between training and test.
- **Training Set B (speaker-overlapped):** the training set contains other recordings of the test speakers. Training size and the test set are the same as in A.

Domain-adversarial (DANN) variants are included as a stress test for removing
speaker information. The paper does not claim that DANN solves speaker leakage;
the results show that speaker identity is hard to suppress and that strict
speaker-independent evaluation is needed for clinical assessment.

## Repository layout

Each experiment has one script for Training Set A (`_A`) and one for Training Set B (`_B`).

| Folder | Contents |
|---|---|
| `data_split/` | `experiment_generator.py` builds the size-matched A and B splits |
| `wav2vec_linear/` | Wav2Vec 2.0 models: linear probe (`C_run_linear_probing`), DANN on the frozen encoder (`run_dann_*_v2`), full fine-tuning (`replicate_huang_scenario_*_v2`), and DANN with fine-tuning (`run_dann_finetune`) |
| `wav2vec_sls/` | Wav2Vec 2.0 with learned layer weighting (SLS) plus DANN, frozen (`Huang_SLS_DANN`) and fine-tuned (`huang_sls_dann_finetune`) |
| `xlsr_egemaps/` | XLS-R embeddings concatenated with eGeMAPS plus DANN, frozen (`XLSR_eGeMaps_DANN`) and fine-tuned (`xlsr_egemaps_dann_finetune`); `legacy/` holds an earlier frozen version |
| `probes/` | `final_unify_probe.py` measures how much speaker identity the learned representations retain |

## Dataset access

This repository does **not** redistribute DAIC-WOZ audio, transcripts, labels,
or other restricted data. Obtain DAIC-WOZ through the official data-access
procedure and update the local paths in the scripts before running them.

Results depend on dataset organization, computing environment, random seed,
and preprocessing, so numbers may vary slightly across environments.

## Quick start

Run all commands from the repository root. Scripts read the splits from
`./experiment_sisman_scientific/` and write results to `./output_*` folders.

```bash
pip install -r requirements.txt

# 1. Build the splits
python data_split/experiment_generator.py

# 2. Train and evaluate, e.g. the frozen Wav2Vec 2.0 + DANN model
python wav2vec_linear/run_dann_A_v2.py
python wav2vec_linear/run_dann_B_v2.py

# 3. Speaker identification probe
python probes/final_unify_probe.py
```

The scripts use the Hugging Face `evaluation_strategy` argument, so
`transformers` must be older than 4.51 (see `requirements.txt`).

## Notes

This is research code released for transparency and reproducibility. It is not
a software package or a clinical tool. Do not commit any DAIC-WOZ material to
this repository; `.gitignore` blocks CSV, audio, and model files.

## Citation

```bibtex
@misc{yeh2026speakingdepressedcontrolledstudy,
      title={Who is Speaking or Who is Depressed? A Controlled Study of Speaker Leakage in Speech-Based Depression Detection},
      author={Hsiang-Chen Yeh and Luqi Sun and Aurosweta Mahapatra and Shreeram Suresh Chandra and Emily Mower Provost and Berrak Sisman},
      year={2026},
      eprint={2604.14354},
      archivePrefix={arXiv},
      primaryClass={eess.AS},
      url={https://arxiv.org/abs/2604.14354},
}
```
