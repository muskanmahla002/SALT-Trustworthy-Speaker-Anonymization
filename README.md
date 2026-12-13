# SALT: Speaker Anonymization
### Reproduction, Extensions and Findings

## Project Overview

This project investigates SALT (Speaker Anonymization), a speech privacy approach designed to hide speaker identity while preserving linguistic content and speech intelligibility.

The work focuses on reproducing the original research findings and extending the evaluation from a Trustworthy Machine Learning perspective.

## Project Objectives

- Protect speaker identity against speaker-recognition attacks.
- Preserve speech intelligibility and pitch characteristics.
- Analyse consistency of pseudo-speaker identities.
- Evaluate robustness against attackers with different levels of knowledge.
- Investigate diversity among anonymized speaker representations.
- Perform controlled experiments with statistical confidence intervals.

## Methodology

The SALT pipeline involves:
1. WavLM feature extraction.
2. Speaker blending using reference-speaker representations.
3. HiFi-GAN-based speech reconstruction.
4. Evaluation of anonymized speech.

## Experimental Contributions

1. **Farthest-Speaker Selection:** Investigated whether selecting distant reference speakers improves privacy.
2. **Consistency Analysis:** Compared per-utterance and per-speaker anonymization keys.
3. **Stronger Attacker Evaluation:** Evaluated ignorant, lazy-informed and informed-key attackers.
4. **Diversity Analysis:** Analysed pseudo-speaker diversity using pairwise cosine distance and PCA.
5. **Controlled Experiments:** Investigated reference-speaker selection and gender effects using bootstrap confidence intervals.

## Key Experimental Results

- Ignorant-attacker EER improved from 32.0% to 43.6% with farthest-speaker selection in the reported comparison.
- Leak cosine decreased from 0.21 to 0.14.
- WER remained approximately 5.1 in that comparison.
- Mean pairwise cosine distance increased from 0.48 to 0.68 as the extrapolation parameter increased from 0 to 2.
- Per-speaker key reuse improved pseudo-speaker consistency.
- Privacy performance varied across attacker threat models.

## Results and Visualizations

The `results/` directory contains the experimental result figures:

| Figure | Description |
|---|---|
| 01 | Reproduction of paper results |
| 02 | EER across attacker models |
| 03 | Privacy–utility trade-off |
| 04 | Diversity and confidence intervals |
| 05 | Speaker consistency |
| 06 | Farthest-speaker selection |
| 07 | Robustness to stronger attackers |

## Evaluation Metrics

- EER – Equal Error Rate
- WER – Word Error Rate
- F0 Correlation – Pitch preservation
- GVD Proxy – Speaker consistency
- Pairwise Cosine Distance – Diversity
- Leak Cosine – Identity similarity

## Technologies and Tools

Python, PyTorch, WavLM, HiFi-GAN, SpeechBrain, ECAPA-TDNN, Whisper, LibriSpeech, NumPy, Pandas and Scikit-learn.

## Project Contributors

- Akriti Jain
- Muskan
- Hanima

## References

Lv et al., SALT speaker anonymization research, ASRU 2023.

**Repository Scope:** This repository currently presents experimental results and visualizations. It does not include the complete executable implementation or experimental dataset.
