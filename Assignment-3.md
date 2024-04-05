## Date and Time
* April.2.2024
* Estimated duration: 10 Hours
* Actual duration: 15 Hours
## Objective
The objective for this project is to perform Non-thresholded Gene set Enrichment Analysis and Visualize my Gene set Enrichment Analysis in Cytoscape.


## Progress

### Gene Enrichment analysis
* Include an introduction to the result of A1. Display data normalization and MDS plot.
* Include an introduction to the result of A2. Display ranked gene preview and heatmap plot.
* Find r package fgsea to perform GSEA instead of using the GSEA app
* Separate data into up-regulate and down-regulate to perform GSEA

### Enrichment Map
* Generate the initial enrichment map using the EnrichmentMap app in Cytoscape.
* Annotate map using AutoAnnoate app
* Collapse map to find main theme

### Interpretation
* Read the original paper, and interpret the paper's result in combination with my result.
* Perform a literature search in Pubmed using terms like breast cancer, MCF7, ... to see other people's results.

## Problem encountered 
The biggest problem I encountered was that I could not find an R package to draw the Enrichment Map, instead, I have to use the Cytoscape app.

## Result and Conclusion
For the MCF7 cell line, the original paper suggests genes that are differentially marked are involved in cell adhesion and cell-surface mediated signalling, which align with our search result in non-threshold GSEA of transportation across membranes. Lots of our results display pathways related to transportation among cell surfaces (Table 4, Table 5), which is an importance factor in both cell adhesion and cell-surface mediate signalling. The result aligns with A2 since using the threshold method, we found a pathway for cell adhesion. Moreover, the main themes we found in the enrichment map are the verapamil action pathway and homeostasis blood coagulation (Figure 7), which are both related to cardiac function. In the original paper, they suggest a large number of genes within the Estrogen Receptor Alpha (ESR1) and Estrogen Receptor Beta (ESR2) pathways, which two are critical for the diverse effects of estrogen in the body, including reproductive health, bone metabolism, cardiovascular function, which align with our result. Our result of cardiac function aligns with the original paper and with our finding in A2 which the top terms include circulatory and blood regulation.

For the MDA-MB-231 cell line, the original paper suggests a relation to the regulation of endocrine-related epigenetic response, which aligns with our result on selenocysteine synthesis, and ribosomalprotein synthesis (Table 6, Table 7). Moreover, our A2 result suggests that the de-regulation of this cell line affects the cell signaling pathway like the regulation of the apoptotic signaling pathway. In our analysis, we can see pathways like different signaling pathways like activation of B cell, correspond with A2 since we know that activation of B cell leads to B-cell receptor-induced apoptosis (Messier et al, 2016).

Moreover, in Charafe-Jauffret et al’s paper, suggests the role of methylation of MCF7 cell line contributes to cell-surface mediated signal, which supports our result of the involvement of MCF7 cells in transportation among cell surface (Charafe-Jauffret et al, 2006). Moreover, regulation of estrogen-involved pathways of this same cell line is also suggested by Deschenes et al, which also supports our search result of the involvement of cardiovascular function (Deschenes et al, 2007).

## Required Reading Notes
* Pathway enrichment analysis aids in understanding the mechanistic implications of gene lists generated from omics experiments.
* Identifies biological pathways enriched in a gene list beyond chance.
* Detailed step-by-step guide for interpreting gene lists from RNA-seq and genome-sequencing experiments.
* Applicable to various omics data types.
* Utilizes innovative visualization techniques.
* Provides comprehensive background and troubleshooting guidelines.
* Uses freely available and frequently updated software such as g:Profiler, GSEA, Cytoscape, and EnrichmentMap.
* The protocol can be executed in approximately 4.5 hours.
* Designed for use by biologists without prior bioinformatics training.

## Reference
Messier TL, Gordon JA, Boyd JR, Tye CE, Browne G, Stein JL, Lian JB, Stein GS. Histone H3 lysine 4 acetylation and methylation dynamics define breast cancer subtypes. Oncotarget. 2016 Feb 2;7(5):5094-109. doi: 10.18632/oncotarget.6922. PMID: 26783963; PMCID: PMC4868673.

Charafe-Jauffret E, Ginestier C, Monville F, Finetti P, Adelaide J, Cervera N, Fekairi S, Xerri L, Jacquemier J, Birnbaum D, Bertucci F. Gene expression profiling of breast cell lines identifies potential new basal markers. Oncogene. 2006; 25:2273-2284.

Deschenes J, Bourdeau V, White JH, Mader S. Regulation of GREB1 transcription by estrogen receptor alpha through a multipartite enhancer spread over 20 kb of upstream flanking sequences. J Biol Chem. 2007; 282:17335-17339.
