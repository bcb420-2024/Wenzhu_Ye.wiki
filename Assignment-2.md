## Date and Time
* Mar.12.2024
* Estimated duration: 10 Hours
* Actual duration: 17 Hours
## Objective
The objective for this assignment is to rank the genes according to their differential expression and to perform thresholded over-representation analysis to highlight dominant themes in your top set of genes.


## Progress

### Differential gene expression
* Include an introduction to the result of A1. Display data normalization and MDS plot.
* Use an MDS plot to design a differential expression model.
* Create model to be used in calculation of differential expression.
* Apply empirical Bayes to compute differential expression for the model. 
* Use Benjamini-Hochberg for multiple hypothesis correction.
* Visualize number of differentially expressed genes with volcano plot.
* Visualize top hits with heatmap.
* Answer discussion question

### ORA
* Perform pathway enrichment analysis for two cell lines individually
* For each cell line, separate the genes based on their differential expression we get from part 1
* Use threshold of adjust p-value of 0.01 (discuss in part 1), and limit term size between 1 and 500. 
* Get results for up and down-regulate genes for two cell lines
* Also perform a query with the whole gene list regardless of cell line and differential expression
* Answer discussion question

### Interpretation
* Read the original paper, and interpret the paper's result in combination with my result.
* Perform a literature search in Pubmed using terms like breast cancer, MCF7, ... to see other people's results.

## Problem encountered 
The biggest problem I encountered is to draw the volcano plot since the original code was not given during class. I had to search online to see other people's solutions. The difficulty is everyone uses different data types and has different methods, which is not suitable for my situation. The solution I found is instead of drawing a fancy plot, I chose to use a scatter plot and choose different color points for different expression groups.

## Result and Conclusion
My result for ORA matches the original paper's result in which we found a common pathway of cell adhesion, cardiovascular function, and endocrine-related epigenetic response. The result is also supported by other people's findings. Also, I successfully finished the differential gene expression analysis and drew a volcano plot and heatmap.

## Required Reading Notes
**Motivation**
* Gene set enrichment analysis is crucial for analyzing high-throughput gene expression data.
* Evaluation of enrichment methods is currently basic and informal.
* Evaluation typically relies on selected datasets and biological reasoning rather than gold standards.

**Result**
* Development of an extensible framework for reproducible benchmarking of enrichment methods.
* Criteria include applicability, gene set prioritization, and detection of relevant processes.
* Framework includes a curated compendium of 75 expression datasets covering 42 human diseases.
* Compendium includes microarray and RNA-seq measurements with precompiled GO/KEGG relevance rankings.
* Comprehensive assessment of 10 major enrichment methods reveals differences in runtime, applicability to RNA-seq data, fraction of enriched gene sets, and recovery of predefined relevance rankings.
* Practical recommendations provided for applying methods to RNA-seq data, interpreting results based on gene set tests, and prioritizing gene sets with high phenotype relevance.

## Reference
Messier T. L., Gordon J. A. R., Boyd J. R., Tye C. E., Browne G., Stein J. L., Lian J. B., Stein G. S. Histone H3 lysine 4 acetylation and methylation dynamics define breast cancer subtypes. Oncotarget. 2016; 7: 5094-5109. Retrieved from https://www.oncotarget.com/article/6922/text/

Geistlinger, L., Csaba, G., Santarelli, M., Ramos, M., Schiffer, L., Turaga, N., Law, C., Davis, S., Carey, V., Morgan, M., Zimmer, R., & Waldron, L. (2021). Toward a gold standard for benchmarking gene set enrichment analysis. Briefings in bioinformatics, 22(1), 545–556. https://doi.org/10.1093/bib/bbz158