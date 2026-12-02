# Hybrid Consensus Framework (HCF)
### Edge-Based, Multimodal Plant Disease Diagnosis

A research project exploring reliable plant disease diagnosis by combining vision-language alignment, instance-conditioned prompting, and semantic consensus.

**Author:** Harsh Aggarwal  
**Affiliation:** Department of Computer Science, Vivekananda Institute of Professional Studies (GGSIPU), New Delhi  
**Project type:** Academic research / major project

---

## Overview

The **Hybrid Consensus Framework (HCF)** is designed to support plant disease diagnosis in low-connectivity agricultural settings. It combines three complementary components:

- **ALBEF-style vision-language alignment** to align visual and textual representations before cross-modal fusion.
- **CoCoOp-style dynamic prompting** to generate image-conditioned prompt tokens rather than relying only on fixed prompts.
- **Semantic Clustering Consensus (SCC)** to compare multiple candidate outputs using cosine similarity and select the most semantically consistent prediction.

The proposed pipeline can also incorporate optional crop and environmental metadata and generate advisory content in Hindi, Tamil, Marathi, and English.

## Architecture

`Image + optional query + metadata`
→ `ALBEF alignment (ViT-B/16 + BERT)`
→ `CoCoOp dynamic prompt adapter`
→ `Metadata fusion`
→ `SCC cosine-similarity voting`
→ `Disease prediction + multilingual advisory`

## Reported Experimental Result

The accompanying research paper reports evaluation on a **15-class PlantVillage subset** covering tomato, potato, and bell pepper:

| Metric | Reported result |
|---|---:|
| Test images | 3,096 |
| Accuracy | 99.77% |
| Macro F1-score | 99.74% |

**Important:** These are results reported in the project paper on controlled PlantVillage images. They should not be interpreted as field performance. Real-world field validation, ablation studies, and measurements on physical edge hardware remain future work.

## Model Design

| Component | Role |
|---|---|
| ViT-B/16 | Image feature extraction |
| BERT (6-layer) | Text representation |
| ALBEF objectives | Image-text alignment |
| CoCoOp Meta-Net | Instance-conditioned prompt generation |
| SCC | Semantic consistency through cosine similarity |
| mT5-small | Planned multilingual advisory generation |

The paper describes a two-phase training strategy: first tune the multimodal backbone, then freeze it while adapting the prompt module, consensus layer, and classifier.

## Repository Status

This repository currently contains the project documentation and research setup. Implementation scripts, trained weights, and reproducible experiment notebooks should be added as they are prepared and validated. The paper describes some components as proposed or planned; this README does not claim that every deployment feature is already implemented.

## Getting Started

The research stack described in the project includes Python, PyTorch, Hugging Face Transformers, timm, torchvision, and TensorBoard.

Create an environment and install the dependencies:

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

No end-to-end training command is provided yet because the executable training pipeline and its configuration files have not been added to this repository.

## Dataset

The paper uses a subset of **PlantVillage**. Please obtain the dataset from its official source and follow its terms of use. Dataset files, private data, and large model checkpoints should not be committed to Git.

## Planned Repository Structure

```text
hybrid-consensus-framework/
├── docs/
│   └── research-scope.md
├── notebooks/              # Reproducible notebooks (to be added)
├── src/                    # Model and training code (to be added)
├── configs/                # Experiment configurations (to be added)
├── .gitignore
├── CITATION.cff
├── LICENSE
├── README.md
└── requirements.txt
```

## Research Scope and Limitations

- The reported benchmark is based on controlled PlantVillage imagery.
- Generalization to field images with complex backgrounds, lighting variation, and occlusion requires further validation.
- Edge-device latency, memory, and power consumption have not yet been established through physical-device measurements.
- Privacy-preserving and federated training are research directions described in the broader project design and should not be assumed to be deployed in the current codebase.

See [the research scope](docs/research-scope.md) for a concise distinction between reported results and future work.

## Citation

If you use or refer to this work, please cite the project as:

> Harsh Aggarwal. *Hybrid Consensus Framework for Edge-based Agriculture*. Research project paper, 2026.

A machine-readable citation is provided in `CITATION.cff`.

## License

Released under the MIT License. See [LICENSE](LICENSE).
