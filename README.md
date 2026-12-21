# Celldega DegaFiles: Xenium human colorectal cancer cohort (BioImage Archive S-BIAD2208)

[Celldega](https://github.com/broadinstitute/celldega) DegaFiles for 14 Xenium sections of human colorectal cancer from 6 patients (tumor center, invasive margin and adjacent normal tissue), ready to view in a Celldega Landscape. This is a **converted copy of part of a public dataset**, not the original data.

## Source and attribution

The data come from this dataset:

> Kirchmair A, Rieder D, Trajanoski Z (2025). *Single-cell integration and multi-modal profiling reveals phenotypes and spatial organization of neutrophils in colorectal cancer* [Data set]. BioImage Archive, S-BIAD2208. https://doi.org/10.6019/S-BIAD2208

- **Authors, as listed on the record:** Alexander Kirchmair ([ORCID](https://orcid.org/0000-0003-2284-7424)) and Dietmar Rieder ([ORCID](https://orcid.org/0000-0003-1754-690X)), data analysts, and Zlatko Trajanoski ([ORCID](https://orcid.org/0000-0002-0636-7351)), corresponding author; Medical University of Innsbruck
- **Licence of the original:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
- **Described in:** Marteau V, et al., *Cancer Cell* (2026), under [How to cite](#how-to-cite)
- **This repository:** a modified copy of the record's Xenium run-2 sections, shared under the same licence, CC BY 4.0 (full text in [LICENSE](LICENSE)). What was changed is listed under [Changes from the original](#changes-from-the-original).

The original authors did not make this copy and have not reviewed or endorsed it. Questions about the data go to the authors; questions about this conversion go to this repository's issues.

The record also holds Xenium scans of other runs (several patients per scan), imaging mass cytometry data and the authors' processed data, which are not included here.

## Contents

One folder per section, named as on the archive (`xenium/crca_xenium_slide<N>/<section>`): `run2_crc_<patient>_<region>`, where the region is `c` (tumor center), `m` (invasive margin) or `n` (adjacent normal). Cells is the count in each section's Xenium output; every cell is kept.

| Section | Patient | Region | Slide | Cells | In the authors' analysis | Files | Size (MB) |
|---|---|---|---|---:|---|---:|---:|
| `run2_crc_d_c` | P_d | tumor center | 3 | 68,766 | no | 19,849 | 207 |
| `run2_crc_d_m` | P_d | invasive margin | 3 | 57,161 | no | 19,113 | 172 |
| `run2_crc_d_n` | P_d | adjacent normal | 3 | 50,568 | yes | 24,049 | 149 |
| `run2_crc_e_c` | P_e | tumor center | 3 | 71,947 | yes | 23,986 | 268 |
| `run2_crc_e_m` | P_e | invasive margin | 3 | 118,594 | yes | 25,809 | 326 |
| `run2_crc_e_n` | P_e | adjacent normal | 3 | 107,533 | yes | 25,500 | 325 |
| `run2_crc_f_c` | P_f | tumor center | 3 | 130,845 | yes | 24,764 | 542 |
| `run2_crc_f_m` | P_f | invasive margin | 4 | 97,249 | yes | 27,194 | 414 |
| `run2_crc_f_n` | P_f | adjacent normal | 3 | 42,984 | yes | 18,973 | 161 |
| `run2_crc_g_c` | P_g | tumor center | 4 | 9,841 | yes | 5,224 | 39 |
| `run2_crc_g_n` | P_g | adjacent normal | 4 | 69,462 | yes | 24,201 | 209 |
| `run2_crc_h_c` | P_h | tumor center | 4 | 97,521 | yes | 26,364 | 423 |
| `run2_crc_h_n` | P_h | adjacent normal | 4 | 98,165 | no | 30,444 | 323 |
| `run2_crc_i_c` | P_i | tumor center | 4 | 150,546 | yes | 29,872 | 478 |

Total: 1,171,182 cells, 325,342 files, 4.0 GB.

Other files:

- `samples.csv`: one row per section, with the patient and region, whether the authors analysed it, Xenium software versions, the source folder with its size and URL, and the DegaFiles' file count, size and URL
- `dataset.json`: a machine-readable summary (source, licence, papers, groups, sections, URLs)
- `CITATION.cff`: how to cite the original dataset and paper
- `LICENSE`: the CC BY 4.0 legal code

## View in Celldega

Each section's DegaFiles are served from `https://raw.githubusercontent.com/broadinstitute/celldega_Xenium_Human_CRC_S-BIAD2208_Cohort/main/<section>`. One section:

```python
import celldega as dega

BASE = "https://raw.githubusercontent.com/broadinstitute/celldega_Xenium_Human_CRC_S-BIAD2208_Cohort/main/{dataset}"

landscape = dega.viz.Landscape(
    technology="Xenium",
    base_url=BASE.format(dataset="run2_crc_d_n"),
    height=600,
)
landscape
```

All 14 sections side by side (needs celldega 0.30 or later):

```python
SECTIONS = [
    "run2_crc_d_c",
    "run2_crc_d_m",
    "run2_crc_d_n",
    "run2_crc_e_c",
    "run2_crc_e_m",
    "run2_crc_e_n",
    "run2_crc_f_c",
    "run2_crc_f_m",
    "run2_crc_f_n",
    "run2_crc_g_c",
    "run2_crc_g_n",
    "run2_crc_h_c",
    "run2_crc_h_n",
    "run2_crc_i_c",
]

landscape = dega.viz.Landscape(
    technology="Xenium",
    base_url=BASE,
    datasets=SECTIONS,
    grid=(4, 4),
    height=700,
)
landscape
```

The authors' cell types are not in this repository. They are in the record's [`xenium/processed/xenium_explorer_annotations.csv`](https://ftp.ebi.ac.uk/biostudies/fire/S-BIAD/208/S-BIAD2208/Files/xenium/processed/xenium_explorer_annotations.csv) (one row per Xenium `cell_id`, 13 types), for the sections marked "yes" above.

## Changes from the original

Each section's Xenium output folder from the archive was converted to DegaFiles with `celldega.pre.main` (celldega 0.30.0), one file per tile (`use_row_groups=False`, `tile_size=250`, `image_tile_layer="all"`). As a result:

- **Images:** the four channels of the multimodal morphology focus image (DAPI, boundary stain, interior RNA stain, interior protein stain) were each rescaled (intensity capped at the 99.9th percentile) and cut into WebP tile pyramids (`pyramid_images/`). The tiles are 8-bit and lossy; the original 16-bit OME-TIFF images are not included.
- **Transcripts and cell boundaries** were split into spatial tiles (`transcript_tiles/`, `cell_segmentation/`), with coordinates in image pixels. `micron_to_image_transform.csv` converts microns to pixels.
- **Cells, genes and counts** were rewritten as Parquet: cell positions (`cell_metadata.parquet`), gene summaries (`meta_gene.parquet`) and per-tile cell-by-gene counts (`cbg/`). No cells were removed.
- **Clusters:** `cell_clusters/` and `df_sig.parquet` hold each section's default graph-based clusters from its Xenium output (`analysis/clustering/gene_expression_graphclust`) and their mean expression. Cluster numbers are per section and don't match across sections, or the authors' cell types.
- **Unchanged:** `cell_feature_matrix.h5` is copied as is from each section, except `run2_crc_f_c`: on the archive that file is an empty folder (checked 2026-12-19), so it was rebuilt from the section's `cell_feature_matrix/` (MEX) folder, with identical counts (130,845 cells x 541 features).
- **Not included:** the morphology images, the transcript and boundary tables in their original formats, and the other Xenium analysis outputs.

## Xenium processing and software versions

All 14 sections are from one Xenium run (slides 3, 4; run name in `samples.csv`): instrument software 3.1.0.0, Xenium Onboard Analysis 3.1.0.4, the predesigned Xenium Human Immuno-Oncology Profiling panel (380 genes, no custom genes), and multimodal cell segmentation with the Xenium Multi-Tissue Stain.

## Caveats

- **Three sections are not in the authors' analysis:** `run2_crc_d_c` (authors used run1_crc_d_c for this patient/region instead); `run2_crc_d_m` (authors used run1_crc_d_m for this patient/region instead); `run2_crc_h_n` (authors used run3_crc_h_n for this patient/region instead). Those runs are in scans of several patients each and are not included here. These three sections have no published cell types.
- **Patients don't all have every region** (P_d: tumor center, invasive margin, adjacent normal; P_e: tumor center, invasive margin, adjacent normal; P_f: tumor center, invasive margin, adjacent normal; P_g: tumor center, adjacent normal; P_h: tumor center, adjacent normal; P_i: tumor center).
- **The authors' cell types** label 65–96% of the cells in each section they analysed (86% overall); the rest were removed in their QC. The label file has no section column, and a few cell IDs (at most 44 per section) occur in more than one section, so match labels to cells per section with care.
- **The clusters included are Xenium's per-section defaults**, not the authors' cell types.

## How to cite

If you use these files, please cite the original dataset and the paper that describes it:

- Kirchmair A, Rieder D, Trajanoski Z. *Single-cell integration and multi-modal profiling reveals phenotypes and spatial organization of neutrophils in colorectal cancer*. BioImage Archive, S-BIAD2208 (2025). https://doi.org/10.6019/S-BIAD2208
- Marteau V, Nemati N, Handler K, Raju D, et al. Single-cell integration and multi-modal profiling reveals phenotypes and spatial organization of neutrophils in colorectal cancer. *Cancer Cell* 44(1), 146–165.e14 (2026). https://doi.org/10.1016/j.ccell.2025.12.003

The record lists the preprint of the paper (bioRxiv, 2024, https://doi.org/10.1101/2024.08.26.609563). `CITATION.cff` has these references with full author lists.

## Licence

Everything in this repository is shared under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (legal code in [LICENSE](LICENSE)), the licence of the original dataset. If you share these files or something made from them, credit the original authors as above, link to the licence, and say what you changed.

The files are provided as is, without warranties of any kind (Section 5 of the licence).
