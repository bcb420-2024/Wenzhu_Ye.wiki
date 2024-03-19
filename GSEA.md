## Date and Time
* Mar.19.2024
* Estimated duration: 2 Hours
* Actual duration: 1.5 Hours
## Objective
Given the ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes, perform a GSEA preranked analysis.

## Procedures 
1. Download GSEA from the official website: https://www.gsea-msigdb.org/gsea/downloads.jsp
1. Download the [mesenchymal vs immuno rank file](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)
1. Go to [baderlab geneset](http://download.baderlab.org/EM_Genesets/) and download [Human_GOBP_AllPathways_no_GO_iea_March_01_2021_symbol.gmt](http://download.baderlab.org/EM_Genesets/March_01_2021/Human/symbol/Human_GOBP_AllPathways_no_GO_iea_March_01_2021_symbol.gmt)
1. Open GSEA -> Run GSEAPreranked, choose downloaded geneset in Gene Sets database, mesenchymal vs immuno rank file in Ranked List. Set max size to 500 and min size to 15.


## Questions
### **Explain the reasons for using each of the above parameters.**



### **What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:**

1. **What is its pvalue, ES, NES and FDR associated with it.**

1. **How many genes in its leading edge?**

1. **What is the top gene associated with this geneset.**