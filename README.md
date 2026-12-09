## Project title: single-cell analysis of CAR-T vs standard-of-care samples
## Author: Robert Nguyen
## Date: Dec 8, 2026

## Project goal and question
This project compares malignant cell populations before and after treatment within each treatment arm: standard of care (SOC) and CAR T cell therapy (CART).

**Hypothesis:** Within each arm, treatment does not change the malignant cells enough to separate pre-treatment from post-treatment cells into distinct clusters.

## Study design

| Arm | Timepoints | Patients |
|-----|------------|----------|
| CAR-T | pre, post | P1, P4, P7, P13 |
| Standard of care (SOC) | pre, post (T1/T2) | P1-P4 |

## Requirements
See the output of sessionInfo below:

```{r}
sessionInfo()

R version 4.5.2 (2025-10-31)
Platform: aarch64-apple-darwin20
Running under: macOS Tahoe 26.7.3

Matrix products: default
BLAS:   /System/Library/Frameworks/Accelerate.framework/Versions/A/Frameworks/vecLib.framework/Versions/A/libBLAS.dylib 
LAPACK: /Library/Frameworks/R.framework/Versions/4.5-arm64/Resources/lib/libRlapack.dylib;  LAPACK version 3.12.1

locale:
[1] en_US.UTF-8/en_US.UTF-8/en_US.UTF-8/C/en_US.UTF-8/en_US.UTF-8

time zone: America/New_York
tzcode source: internal

attached base packages:
[1] stats4    stats     graphics  grDevices utils     datasets  methods   base     

other attached packages:
 [1] DESeq2_1.50.2               SummarizedExperiment_1.40.0 Biobase_2.70.0              MatrixGenerics_1.22.0       matrixStats_1.5.0           GenomicRanges_1.62.1       
 [7] Seqinfo_1.0.0               IRanges_2.44.0              S4Vectors_0.48.1            BiocGenerics_0.56.0         generics_0.1.4              infercnv_1.26.0            
[13] DoubletFinder_2.0.6         future_1.75.0               glmGamPoi_1.22.0            patchwork_1.3.2             Seurat_5.5.1                SeuratObject_5.4.0         
[19] sp_2.2-3                    hdf5r_1.3.12                readxl_1.5.0                lubridate_1.9.5             forcats_1.0.1               stringr_1.6.0              
[25] dplyr_1.2.1                 purrr_1.2.2                 readr_2.2.0                 tidyr_1.3.2                 tibble_3.3.1                ggplot2_4.0.3              
[31] tidyverse_2.0.0             here_1.0.2                 

loaded via a namespace (and not attached):
  [1] RcppAnnoy_0.0.23            splines_4.5.2               later_1.4.8                 bitops_1.1-0                fields_17.3                 cellranger_1.1.0           
  [7] polyclip_1.10-7             fastDummies_1.7.6           lifecycle_1.0.5             fastcluster_1.3.0           edgeR_4.8.2                 doParallel_1.0.17          
 [13] rprojroot_2.1.1             globals_0.19.1              lattice_0.23-1              MASS_7.3-66                 magrittr_2.0.5              limma_3.66.0               
 [19] plotly_4.12.1               rmarkdown_2.31              yaml_2.3.12                 httpuv_1.6.17               otel_0.2.0                  sctransform_0.4.3          
 [25] spam_2.11-4                 spatstat.sparse_3.2-0       reticulate_1.46.0           cowplot_1.2.0               pbapply_1.7-4               RColorBrewer_1.1-3         
 [31] multcomp_1.4-32             maps_3.4.3                  abind_1.4-8                 Rtsne_0.17                  TH.data_1.1-5               sandwich_3.1-3             
 [37] ggrepel_0.9.8               irlba_2.3.7                 listenv_1.0.0               spatstat.utils_3.2-4        goftest_1.2-3               RSpectra_0.16-2            
 [43] spatstat.random_3.5-1       fitdistrplus_1.2-6          parallelly_1.48.0           DelayedMatrixStats_1.32.0   coin_1.4-5                  codetools_0.2-20           
 [49] DelayedArray_0.36.1         tidyselect_1.2.1            futile.logger_1.4.9         farver_2.1.2                rjags_4-17                  spatstat.explore_3.8-2     
 [55] jsonlite_2.0.0              progressr_1.0.0             iterators_1.0.14            ggridges_0.5.7              survival_3.8-11             systemfonts_1.3.2          
 [61] foreach_1.5.2               tools_4.5.2                 ragg_1.5.2                  ica_1.0-3                   Rcpp_1.1.2                  glue_1.8.1                 
 [67] gridExtra_2.3.1             SparseArray_1.10.10         xfun_0.60                   withr_3.0.3                 BiocManager_1.30.27         formatR_1.14               
 [73] fastmap_1.2.0               caTools_1.18.4              digest_0.6.39               parallelDist_0.2.7          timechange_0.4.0            R6_2.6.1                   
 [79] mime_0.13                   textshaping_1.0.5           scattermore_1.2             gtools_3.9.5                tensor_1.5.1                dichromat_2.0-1            
 [85] spatstat.data_3.1-9         utf8_1.2.6                  data.table_1.18.6.1         httr_1.4.8                  htmlwidgets_1.6.4           S4Arrays_1.10.1            
 [91] uwot_0.2.4                  pkgconfig_2.0.3             gtable_0.3.6                modeltools_0.2-24           lmtest_0.9-40               S7_0.2.2                   
 [97] SingleCellExperiment_1.32.0 XVector_0.50.0              htmltools_0.5.9             dotCall64_1.2               scales_1.4.0                png_0.1-9                  
[103] phyclust_0.1-34             spatstat.univar_3.2-0       lambda.r_1.2.4              knitr_1.51                  rstudioapi_0.19.0           tzdb_0.5.0                 
[109] reshape2_1.4.5              coda_0.19-4.1               nlme_3.1-170                zoo_1.9-0                   KernSmooth_2.23-27          libcoin_1.0-13             
[115] parallel_4.5.2              miniUI_0.1.2                vipor_0.4.7                 ggrastr_1.0.2               pillar_1.11.1               grid_4.5.2                 
[121] vctrs_0.7.3                 gplots_3.3.0                RANN_2.6.3                  promises_1.5.0              beachmat_2.26.0             xtable_1.8-8               
[127] cluster_2.1.8.3             beeswarm_0.4.0              evaluate_1.0.5              locfit_1.5-9.12             mvtnorm_1.4-2               futile.options_1.0.1       
[133] cli_3.6.6                   compiler_4.5.2              rlang_1.3.0                 future.apply_1.20.2         labeling_0.4.3              argparse_2.3.1             
[139] plyr_1.8.9                  ggbeeswarm_0.7.3            stringi_1.8.9               BiocParallel_1.44.0         viridisLite_0.4.3           deldir_2.0-4               
[145] spatstat.geom_3.8-2         Matrix_1.7-6                RcppHNSW_0.7.0              hms_1.1.4                   sparseMatrixStats_1.22.0    bit64_4.8.4                
[151] statmod_1.5.2               shiny_1.14.0                ROCR_1.0-12                 igraph_2.3.3                RcppParallel_6.2.1          bit_4.6.0                  
[157] ape_5.8-1                  
```
## Analysis workflow

1. Load the data and the authors' metadata.
2. Filter cells using the authors' published cell-type annotations.
3. Subset malignant cells.
4. Downsample to at most 1000 cells per sample (random seed: `123`).
5. Perform standard QC using nFeature, nCount, and percent_mt as detailed below:

``` {r}
nCount_lower     <- 1000
nFeature_lower   <- 500
nCount_upper     <- 100000
nFeature_upper   <- 10000
percent_mt_upper   <- 10
```
6. Normalize with SCTransform with each sample and merge objects to perform PCA to determine the optimal number of PCs for each dataset.
7. Perform DoubletFinder to filter out doulblets
8. Rerun normalization with SCTransform with the filtered singlets list and then merge objects to perform PCA to determine the optimal number of PCs for each dataset.
9. Perform clustering using UMAP and tSNE for singlets.

## Repository structure

```
<repo>/
├── raw_data/* 
│    └── sample_info/
│    └── GSE274546_RAW/
│    └── GSE296419_RAW/
├── ProcessingData/
├── Figures/
│    └── Step2/
│    └── Step3/
│    └── Step4/
│    └── Step5/
├── GCB5350_final_project.Rmd               # Source code
└── README.md
```

## Data
The raw_data folder is already prepared in P00_Final_Project_Data. The raw_data folder should be organized as below:
### GSE274546_RAW folder should consist:
celltype_meta_data_2025_01_08.RDS	
GSM8452588_P3T1_umi_counts.RDS
GSM8452584_P1T1_umi_counts.RDS		
GSM8452589_P3T2_umi_counts.RDS
GSM8452585_P1T2_umi_counts.RDS		
GSM8452590_P4T1_umi_counts.RDS
GSM8452586_P2T1_umi_counts.RDS		
GSM8452591_P4T2_umi_counts.RDS
GSM8452587_P2T2_umi_counts.RDS

### GSE296419_RAW folder should consist:
GSM8970155_cell_type_annotation_Tumor_P1_Pre.csv
GSM8970155_Tumor_P1_Pre_cellbender_output_FPR_0.0_filtered_seurat.h5
GSM8970156_cell_type_annotation_Tumor_P1_Post.csv
GSM8970156_Tumor_P1_Post_cellbender_output_FPR_0.0_filtered_seurat.h5
GSM8970157_cell_type_annotation_Tumor_P4_Pre.csv
GSM8970157_Tumor_P4_Pre_cellbender_output_FPR_0.0_filtered_seurat.h5
GSM8970158_cell_type_annotation_Tumor_P4_Post.csv
GSM8970158_Tumor_P4_Post_cellbender_output_FPR_0.0_filtered_seurat.h5
GSM8970159_cell_type_annotation_Tumor_P7_Pre.csv
GSM8970159_Tumor_P7_Pre_cellbender_output_FPR_0.0_filtered_seurat.h5
GSM8970160_cell_type_annotation_Tumor_P7_Post.csv
GSM8970160_Tumor_P7_Post_cellbender_output_FPR_0.0_filtered_seurat.h5
GSM9543458_cell_type_annotation_Tumor_P13_Pre.csv
GSM9543458_tumor_P13_Pre_cellbender_output_FPR_0.0_filtered_seurat.h5
GSM9543459_cell_type_annotation_Tumor_P13_Post.csv

### sample_info folder should consist:
GSE274546_primary.xlsx  
GSE274546_recurrent.xlsx  
GSE296419_post_CART.xlsx  
GSE296419_pre_CART.xlsx

## How to run
STEP 1: Clone the repository
```bash
git clone https://github.com/cuongnguyen980415/GCB5350_final_project.git
cd GCB5350_final_project
```
STEP 2: Move the raw_data folder to the working directory (GCB5350_final_project) and make ProcessingData and Figures folder as described above

STEP 3: Installs DoulbletFinder on CoCalc
(Might need sudo)
```r
remotes::install_github(‘chris-mcginnis-ucsf/DoubletFinder’, force = TRUE)
```

STEP 4: Run the following command 
```bash
Rscript -e 'rmarkdown::render("GCB5350_final_project.Rmd", output_format = "html_document")'
```

## Outputs

### The display of merit are UMAP and tSNE clusering plots after DoubletFinder in Figures/Step5

| File | Description |
|------|-------------|
| `Figures/Step2` | Violin plots for nFeature, nCount, and percent.mt & Scatter plots for nFeature and nCount prior to DoubletFinder |
| `Figures/Step3` | Dim heatmaps and elbow plots to determine the number of PCs for CART and SOC datasets & UMAP and tSNE clusering plots prior to DoubletFinder|
| `Figures/Step5` | Dim heatmaps and elbow plots to determine the number of PCs for CART and SOC datasets & UMAP and tSNE clusering plots after DoubletFinder|

## Citation
CART dataset:
Freeburg, N. F., Chafamo, D., Konanur Gopikrishna, G., Murphy, R. M., Peng, J. J., Parthasarathy, S., Dumont, S., Estrada, E. G., Logun, M. T., Sun, Y., Wang, X., Grover, P., Rodriguez, J. L., Zhang, D. L., Park, K., Fu, Y., Ben Hamouda, N., Hernandez-Verdin, I., Lamrani, L., Hicks, K. A., … Silverbush, D. (2026). The critical role of the endogenous immune compartment after CAR T cell therapy in recurrent GBM. Cell, 189(17), 5340–5358.e12. https://doi.org/10.1016/j.cell.2026.05.026 

SOC dataset: 
Nomura, M., Spitzer, A., Johnson, K. C., Garofano, L., Nehar-Belaid, D., Galili Darnell, N., Greenwald, A. C., Bussema, L., Oh, Y. T., Varn, F. S., D'Angelo, F., Gritsch, S., Anderson, K. J., Migliozzi, S., Gonzalez Castro, L. N., ChowdhFury, T., Robine, N., Reeves, C., Park, J. B., Lipsa, A., … Tirosh, I. (2025). The multilayered transcriptional architecture of glioblastoma ecosystems. Nature genetics, 57(5), 1155–1167. https://doi.org/10.1038/s41588-025-02167-5
