## Date and Time
* Mar.7.2024
* Estimated duration: 2 Hours
* Actual duration: 1.5 Hours
## Objective
Use this list of genes as your query set and run an enrichment analysis.
## Procedures 
1. Upload genelist.txt on to g:profiler
1. Under "Advanced options" select to Benjamini-Hochberg FDR
1. Under "Data sources", select Reactome, Go biological process, and Wiki pathways only
1. Click run query
## Questions
### **What is the top term returned in each data source?**

* Reactome: Immune System
* GO biological process: Immune system process
* Wiki pathways: TYROBP causal network in microglia

### **How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)**

* Reactome: Immune System - 2052
* GO biological process: Immune system process - 2776
* Wiki pathways: TYROBP causal network in microglia - 60

### **How many genes from our query are found in the above genesets?**

* Reactome: Immune System - 218
* GO biological process: Immune system process - 287
* Wiki pathways: TYROBP causal network in microglia - 27

### **Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?**

Yes. The top result for GO biological process is antigen processing and presentation, and for Reactome is Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell.

### **Which of the 4 ovarian cancer expression subtypes do you think this list represents?**

Since the top results for all three data sources are related to immunity, I think the immunoreactive subtype is the subtype the list represents.

### **Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?**

TFEC is associated with GO biological process terms only, which are response to stimulus, response to stress, cellular response to stimulus, positive regulation of biological process.




