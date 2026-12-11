# SpatioProfiler

SpatioProfiler is a suite of six browser-based R Shiny applications for the analysis and visualization of spatial omics data, from raw vendor output to publication-ready figures and tables, without writing code. Each application is built for one platform and all six share the same menus, defaults, figure and table formats, Run Log and Bulk Downloads, so that a user who has learned one can use the others.

SpatioProfiler is available at https://www.gudalab-rtools.net/SpatioProfiler

This website is free and open to all users and there is no login requirement.

![SpatioProfiler workflow](flowcharts/SpatioProfiler_all_apps_workflow_web.jpg)

Zenodo: [![DOI](https://zenodo.org/badge/github/1456997027.svg)](https://doi.org/10.5281/zenodo.25096791)

## The six applications

| Application | Platform | Data type | Spatial unit | Web app | GitHub | Zenodo |
| --- | --- | --- | --- | --- | --- | --- |
| **XeniumFlow** | 10x Genomics Xenium | Imaging-based single cell | Segmented cells | [www.gudalab-rtools.net/XeniumFlow](https://www.gudalab-rtools.net/XeniumFlow) | [GudaLab/XeniumFlow](https://github.com/GudaLab/XeniumFlow) | [![DOI](https://zenodo.org/badge/github/1457052684.svg)](https://doi.org/10.5281/zenodo.25097016) |
| **MerscopeFlow** | Vizgen MERSCOPE | Imaging-based single cell | Segmented cells | [www.gudalab-rtools.net/MerscopeFlow](https://www.gudalab-rtools.net/MerscopeFlow) | [GudaLab/MerscopeFlow](https://github.com/GudaLab/MerscopeFlow) | [![DOI](https://zenodo.org/badge/github/1457033930.svg)](https://doi.org/10.5281/zenodo.25097102) |
| **CosmxFlow** | Bruker CosMx SMI | Imaging-based single cell | Segmented cells | [www.gudalab-rtools.net/CosmxFlow](https://www.gudalab-rtools.net/CosmxFlow) | [GudaLab/CosmxFlow](https://github.com/GudaLab/CosmxFlow) | [![DOI](https://zenodo.org/badge/github/1457044523.svg)](https://doi.org/10.5281/zenodo.25096941) |
| **GeomxFlow** | GeoMx Digital Spatial Profiler (DSP) | Region-based | Regions (AOI segments) | [www.gudalab-rtools.net/GeomxFlow](https://www.gudalab-rtools.net/GeomxFlow) | [GudaLab/GeomxFlow](https://github.com/GudaLab/GeomxFlow) | [![DOI](https://zenodo.org/badge/github/1457004114.svg)](https://doi.org/10.5281/zenodo.25097130) |
| **TetonFlow** | Element Biosciences AVITI24 Teton cytoprofiling | Cytoprofiling | Cultured cells in flow-cell wells | [www.gudalab-rtools.net/TetonFlow](https://www.gudalab-rtools.net/TetonFlow) | [GudaLab/TetonFlow](https://github.com/GudaLab/TetonFlow) | [![DOI](https://zenodo.org/badge/github/1457025437.svg)](https://doi.org/10.5281/zenodo.25097148) |
| **VisiumFlow** | 10x Genomics Visium and Visium HD | Sequencing-based | Spots, Visium HD bins or Visium HD cells | [www.gudalab-rtools.net/VisiumFlow](https://www.gudalab-rtools.net/VisiumFlow) | [GudaLab/VisiumFlow](https://github.com/GudaLab/VisiumFlow) | [![DOI](https://zenodo.org/badge/github/1457058535.svg)](https://doi.org/10.5281/zenodo.25097183) |

### XeniumFlow

XeniumFlow is a browser-based R Shiny application for 10x Genomics Xenium in situ data.

- **Input:** One ZIP per sample; Separate files; Sample manifest (CSV, optional); Saved XeniumFlow object (.rds).
- **Spatial Analysis:** Spatial Images; Interactive ROI; Spatial Statistics; Neighborhoods and Niches; Spatial Domains; Spatial Gradients.
- **Advanced Analysis:** Subclustering; Trajectory and Pseudotime; Cell-Cell Communication; Gene Network; GO Enrichment, GSEA and Pathway Analysis; Pathway and TF Activity.
- **Web app:** https://www.gudalab-rtools.net/XeniumFlow
- **GitHub:** https://github.com/GudaLab/XeniumFlow

### MerscopeFlow

MerscopeFlow is a browser-based R Shiny application for Vizgen MERSCOPE data.

- **Input:** One ZIP per sample; Separate files; Sample manifest (CSV, optional); Saved MerscopeFlow object (.rds).
- **Spatial Analysis:** Spatial Images; Interactive ROI; Spatial Statistics; Neighborhoods and Niches; Spatial Domains; Spatial Gradients.
- **Advanced Analysis:** Subclustering; Trajectory and Pseudotime; Cell-Cell Communication; Gene Network; GO Enrichment, GSEA and Pathway Analysis; Pathway and TF Activity.
- **Web app:** https://www.gudalab-rtools.net/MerscopeFlow
- **GitHub:** https://github.com/GudaLab/MerscopeFlow

### CosmxFlow

CosmxFlow is a browser-based R Shiny application for Bruker CosMx Spatial Molecular Imager (SMI) data.

- **Input:** One ZIP per sample; Separate files; Sample manifest (CSV, optional); Saved CosmxFlow object (.rds).
- **Spatial Analysis:** Spatial Images; Interactive ROI; Spatial Statistics; Neighborhoods and Niches; Spatial Domains; Spatial Gradients.
- **Advanced Analysis:** Subclustering; Trajectory and Pseudotime; Cell-Cell Communication; Gene Network; GO Enrichment, GSEA and Pathway Analysis; Pathway and TF Activity.
- **Web app:** https://www.gudalab-rtools.net/CosmxFlow
- **GitHub:** https://github.com/GudaLab/CosmxFlow

### GeomxFlow

GeomxFlow is a browser-based R Shiny application for GeoMx Digital Spatial Profiler (DSP) data.

- **Input:** DCC files (.zip); PKC file (.pkc or .zip); Annotation workbook (.xlsx); OME-TIFF image(s), optional.
- **Spatial Analysis:** Spatial Images; Interactive ROI; Cell Type Deconvolution.
- **Advanced Analysis:** GO Enrichment; GSEA; Pathway Analysis; Pathway and TF Activity.
- **Web app:** https://www.gudalab-rtools.net/GeomxFlow
- **GitHub:** https://github.com/GudaLab/GeomxFlow

### TetonFlow

TetonFlow is a browser-based R Shiny application for spatial cytoprofiling runs from the Element Biosciences AVITI24 with the Teton workflow.

- **Input:** Cells2Stats output (.zip); Cells2Stats files; Stain images, optional.
- **Spatial Analysis:** Spatial Images; Spatial Statistics; Morphology.
- **Advanced Analysis:** Batch Comparisons; Integrative Analysis; Trajectory and Pseudotime; GO Enrichment, GSEA and Pathway Analysis.
- **Web app:** https://www.gudalab-rtools.net/TetonFlow
- **GitHub:** https://github.com/GudaLab/TetonFlow

### VisiumFlow

VisiumFlow is a browser-based R Shiny application for 10x Genomics Visium and Visium HD spatial transcriptomics data.

- **Input:** Space Ranger h5; Matrix files; Visium HD bins; Visium HD cell segmentation; Saved VisiumFlow object (.rds).
- **Spatial Analysis:** Spatial Statistics; Spatial Domains; Cell Type Deconvolution; Neighborhoods and Niches; Region and Boundary Analysis; Differential Spatial Patterns; Spatial CNV; Pathway and TF Activity; Spatial Gradients.
- **Advanced Analysis:** Gene Network; GO Enrichment, Pathway Analysis and GSEA; Cell-Cell Communication; Trajectory and Pseudotime; Co-expression Network; TF Regulatory Network; Subclustering.
- **Web app:** https://www.gudalab-rtools.net/VisiumFlow
- **GitHub:** https://github.com/GudaLab/VisiumFlow

## Shared features

- One workflow in every application: Data Upload, Quality Control, Normalization, Clustering and UMAP, Cell Annotation, Markers and DE, Gene Plots and Condition Comparison, then the Spatial Analysis and Advanced Analysis menus.
- Built-in public example data in every application, loaded with one click.
- Menus unlock in order, so a page opens only when the step it needs has finished.
- Every figure as JPG, PNG, TIFF, PDF, SVG, BMP, EPS or PS, and every table as CSV.
- **Run Log** with every parameter, a live console and Cancel running analysis.
- **Bulk Downloads**: one ZIP with a folder for each menu, the run report and the session information.
- A **Manual** in each application with the result and run time of a reference run.

## Run an application locally

Every application can also be run on your own computer (R >= 4.5). Missing packages are installed the first time an application starts.

```r
install.packages('shiny')
shiny::runGitHub('XeniumFlow', 'GudaLab')
shiny::runGitHub('MerscopeFlow', 'GudaLab')
shiny::runGitHub('CosmxFlow', 'GudaLab')
shiny::runGitHub('GeomxFlow', 'GudaLab')
shiny::runGitHub('TetonFlow', 'GudaLab')
shiny::runGitHub('VisiumFlow', 'GudaLab')
```

Run one of the `runGitHub` lines for the application you need. See the README of each application for its prerequisites and input formats.

## This repository

This repository holds the SpatioProfiler landing page (`index.html`) and the workflow charts (`flowcharts/`). The applications themselves are in their own repositories, listed above.

## Citation

A paper describing SpatioProfiler is in preparation. 

VisiumFlow is the next version of VST-DAVis; for VisiumFlow please cite:

Jagadesan S, Guda C. VST-DAVis: an R Shiny application and web-browser for spatial transcriptomics data analysis and visualization. *Bioinformatics Advances*, Volume 6, Issue 1, 2026, vbag007. https://doi.org/10.1093/bioadv/vbag007

## Developers

Sankarasubramanian Jagadesan and Babu Guda, University of Nebraska Medical Center. Part of [Gudalab-Rtools](https://www.gudalab-rtools.net).

Questions and bug reports: please open an issue in the repository of the application concerned.
