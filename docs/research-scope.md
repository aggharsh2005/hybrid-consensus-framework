# Research Scope and Reproducibility Notes

## Project objective

The Hybrid Consensus Framework (HCF) explores multimodal plant disease diagnosis for low-connectivity agricultural settings. Its proposed components are ALBEF-style vision-language alignment, CoCoOp-style instance-conditioned prompting, and a Semantic Clustering Consensus (SCC) mechanism based on cosine similarity.

## Results reported in the paper

The paper reports 99.77% accuracy and 99.74% macro F1-score on 3,096 test images from a 15-class PlantVillage subset covering tomato, potato, and bell pepper.

These values are paper-reported benchmark results, not independently reproduced by this repository at this stage. PlantVillage images are controlled and do not establish performance under field conditions.

## Proposed or future work

The project document identifies the following as requiring further implementation or validation:

- Field-image evaluation under lighting changes, occlusion, and background variation.
- Ablation studies for alignment, prompting, metadata fusion, and consensus.
- Latency, memory, and power measurements on physical edge hardware.
- Validation of multilingual advisory generation.
- Further evaluation of privacy-preserving and federated training components.

## Reproducibility

The repository needs the executable notebooks or source modules, exact dependency versions, dataset split definitions, random seeds, and training/evaluation commands before the reported results can be independently reproduced. Do not upload private datasets, credentials, or large model checkpoints.
