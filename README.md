# mLLMCelltype Reproducibility

This repository contains the code and data necessary to reproduce the results presented in our paper.

## Data Availability

All analyses in this study were performed using publicly accessible datasets.

### Comprehensive Cellular Atlas Datasets

| Dataset | Description | Source | Link |
|---------|-------------|--------|------|
| **Tabula Sapiens (TS)** | Multi-organ human cell atlas | UCSC Cell Browser | https://cells.ucsc.edu/?ds=tabula-sapiens |
| **Human Cell Landscape (HCL)** | Comprehensive human cell atlas | figshare | https://figshare.com/articles/dataset/HCL_DGE_Data/7235471 |
| **Mouse Cell Atlas (MCA)** | Comprehensive mouse cell atlas | figshare | https://figshare.com/s/865e694ad06d5857db4b |

### Tissue-Specific Atlas Datasets

| Dataset | Description | Source | Link |
|---------|-------------|--------|------|
| **Human Lung Cell Atlas (HLCA)** | Integrated human lung atlas (2.4M cells) | CELLxGENE | https://cellxgene.cziscience.com/e/9f222629-9e39-47d0-b83f-e08d610c7479.cxg/ |
| **Lung Cell Atlas (LCA)** | Lung cell atlas collection | CELLxGENE | https://cellxgene.cziscience.com/collections/5d445965-6f1a-4b68-ba3a-b8f765155d3a |
| **Developmental Human Thymus** | Thymus atlas (250K+ cells, childhood to adulthood) | CELLxGENE | https://cellxgene.cziscience.com/collections/de13e3e2-23b6-40ed-a413-e9e12d7d3910 |
| **Human Neural Organoid Cell Atlas (HNOCA)** | Neural organoid cell atlas | CELLxGENE | https://cellxgene.cziscience.com/collections/de379e5f-52d0-498c-9801-0f850823c847 |
| **Lifespan Immune Atlas** | Human peripheral immune cells across lifespan | Synapse | https://www.synapse.org/Synapse:syn61609846 |

### Cross-Tissue and Reference Datasets

| Dataset | Description | Source | Link |
|---------|-------------|--------|------|
| **HuBMAP** | Human BioMolecular Atlas Project | Azimuth Portal | https://azimuth.hubmapconsortium.org/ |
| **GTEx** | Genotype-Tissue Expression project | GTEx Portal | https://gtexportal.org/home/datasets |

### Technology-Specific and Disease-Related Datasets

| Dataset | Description | Source | Accession/Link |
|---------|-------------|--------|----------------|
| **Drop-seq data** | Alternative sequencing platform | HLCA subset | Subset from HLCA by study field |
| **snRNA-seq data** | Single-nucleus RNA-seq | HLCA subset | Subset from HLCA by study field |
| **BCL (B-cell lymphoma)** | Disease dataset | Zenodo | https://zenodo.org/record/7813151 |
| **Colon Cancer** | Cancer dataset | GEO | GSE132465 |
| **Lung Cancer** | Cancer dataset | GEO | GSE131907 |

### Reference Databases for Baseline Methods

| Resource | Description | Link |
|----------|-------------|------|
| **Cell Ontology (CL)** | Standardized cell type nomenclature | https://obofoundry.org/ontology/cl.html |
| **Monaco Immune Data** | Reference for SingleR (immune tissues) | Via `celldex` R package |
| **Blueprint/ENCODE** | Reference for SingleR (broad tissues) | Via `celldex` R package |

### popV Pretrained Models (Hugging Face)

All 78 models available at: https://huggingface.co/popV

**Tabula Sapiens (Human):**
| Model | Link |
|-------|------|
| popV/tabula_sapiens_All_Cells | https://huggingface.co/popV/tabula_sapiens_All_Cells |
| popV/tabula_sapiens_Blood | https://huggingface.co/popV/tabula_sapiens_Blood |
| popV/tabula_sapiens_Endothelium | https://huggingface.co/popV/tabula_sapiens_Endothelium |
| popV/tabula_sapiens_Fat | https://huggingface.co/popV/tabula_sapiens_Fat |
| popV/tabula_sapiens_Germline | https://huggingface.co/popV/tabula_sapiens_Germline |
| popV/tabula_sapiens_Lung | https://huggingface.co/popV/tabula_sapiens_Lung |
| popV/tabula_sapiens_Neural | https://huggingface.co/popV/tabula_sapiens_Neural |
| popV/tabula_sapiens_Vasculature | https://huggingface.co/popV/tabula_sapiens_Vasculature |

**Tabula Muris (Mouse):**
| Model | Link |
|-------|------|
| popV/tabula_muris_All | https://huggingface.co/popV/tabula_muris_All |
| popV/tabula_muris_All_10x | https://huggingface.co/popV/tabula_muris_All_10x |
| popV/tabula_muris_All_Smart-seq2 | https://huggingface.co/popV/tabula_muris_All_Smart-seq2 |
| popV/tabula_muris_Adipose_tissue | https://huggingface.co/popV/tabula_muris_Adipose_tissue |
| popV/tabula_muris_Aorta | https://huggingface.co/popV/tabula_muris_Aorta |
| popV/tabula_muris_Bladder_lumen_10x | https://huggingface.co/popV/tabula_muris_Bladder_lumen_10x |
| popV/tabula_muris_Bladder_lumen_Smart-seq2 | https://huggingface.co/popV/tabula_muris_Bladder_lumen_Smart-seq2 |
| popV/tabula_muris_Bone_marrow_10x | https://huggingface.co/popV/tabula_muris_Bone_marrow_10x |
| popV/tabula_muris_Brain_non-myeloid_cells | https://huggingface.co/popV/tabula_muris_Brain_non-myeloid_cells |
| popV/tabula_muris_Brown_adipose_tissue | https://huggingface.co/popV/tabula_muris_Brown_adipose_tissue |
| popV/tabula_muris_Diaphragm | https://huggingface.co/popV/tabula_muris_Diaphragm |
| popV/tabula_muris_Gonadal_fat_pad | https://huggingface.co/popV/tabula_muris_Gonadal_fat_pad |
| popV/tabula_muris_Heart_10x | https://huggingface.co/popV/tabula_muris_Heart_10x |
| popV/tabula_muris_Heart_Smart-seq2 | https://huggingface.co/popV/tabula_muris_Heart_Smart-seq2 |
| popV/tabula_muris_Kidney_Smart-seq2 | https://huggingface.co/popV/tabula_muris_Kidney_Smart-seq2 |
| popV/tabula_muris_Large_intestine_10x | https://huggingface.co/popV/tabula_muris_Large_intestine_10x |
| popV/tabula_muris_Large_intestine_Smart-seq2 | https://huggingface.co/popV/tabula_muris_Large_intestine_Smart-seq2 |
| popV/tabula_muris_Limb_muscle_Smart-seq2 | https://huggingface.co/popV/tabula_muris_Limb_muscle_Smart-seq2 |
| popV/tabula_muris_Liver_10x | https://huggingface.co/popV/tabula_muris_Liver_10x |
| popV/tabula_muris_Liver_Smart-seq2 | https://huggingface.co/popV/tabula_muris_Liver_Smart-seq2 |
| popV/tabula_muris_Lung_Smart-seq2 | https://huggingface.co/popV/tabula_muris_Lung_Smart-seq2 |
| popV/tabula_muris_Mammary_gland_Smart-seq2 | https://huggingface.co/popV/tabula_muris_Mammary_gland_Smart-seq2 |
| popV/tabula_muris_Mesenteric_fat_pad | https://huggingface.co/popV/tabula_muris_Mesenteric_fat_pad |
| popV/tabula_muris_Pancreas_10x | https://huggingface.co/popV/tabula_muris_Pancreas_10x |
| popV/tabula_muris_Pancreas_Smart-seq2 | https://huggingface.co/popV/tabula_muris_Pancreas_Smart-seq2 |
| popV/tabula_muris_Skin_of_body_10x | https://huggingface.co/popV/tabula_muris_Skin_of_body_10x |
| popV/tabula_muris_Skin_of_body_Smart-seq2 | https://huggingface.co/popV/tabula_muris_Skin_of_body_Smart-seq2 |
| popV/tabula_muris_Spleen_Smart-seq2 | https://huggingface.co/popV/tabula_muris_Spleen_Smart-seq2 |
| popV/tabula_muris_Subcutaneous_adipose_tissue | https://huggingface.co/popV/tabula_muris_Subcutaneous_adipose_tissue |
| popV/tabula_muris_Thymus_10x | https://huggingface.co/popV/tabula_muris_Thymus_10x |
| popV/tabula_muris_Thymus_Smart-seq2 | https://huggingface.co/popV/tabula_muris_Thymus_Smart-seq2 |
| popV/tabula_muris_Tongue_Smart-seq2 | https://huggingface.co/popV/tabula_muris_Tongue_Smart-seq2 |
| popV/tabula_muris_Trachea_10x | https://huggingface.co/popV/tabula_muris_Trachea_10x |
| popV/tabula_muris_Trachea_Smart-seq2 | https://huggingface.co/popV/tabula_muris_Trachea_Smart-seq2 |
