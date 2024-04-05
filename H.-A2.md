# Objective
 * Take the normalized expression data that was created in Assignment #1 and rank the genes according to differential expression. 
 * Perform thresholded over-representation analysis to highlight dominant themes in the top set of genes.
 * Conduct differential expression analysis with the normalized expression set from A1
 * Define a model design to be used to calculate differential expression 
 * With our significantly up-regulated and down-regulated set of genes run a thresholded gene set enrichment analysis 
 * Interpret our results and relate them back to the initial data and question.

# Duration
 * **Estimate**: 25 hours
 * **Actual**: 49 hours

# Work Done
## Background
To familiarize the readers of this part of the project with the previous work. I created a background section. This section introduced the study, the GEO experiment, the dataset. I divided this section into 4 parts: 
* The Study
* The Data
* Data Filtering
* Normalization. 

The purpose of this section is to provide a summary of the experiment as well as what we did in A1. It is also to relate the work done to what we intend to do in this experiment. I included figures and graphics that helped describe the data and the processing done in A1. 

**Bonus** : I started exploring the visual mode for R Markdowns in R studio for the first time. This feature allows you to visualize the markdown in the format that it would be knitted in while also allowing you to edit and modify the markdown in this mode. This has been great because I can instantly visualize my changes and how they affect the final version. 

## Factor Selection and Model Complexity Issues

An issue I faced with my data is that the data was a bit complicated. This was because we had 4 cell lines, and for each of the 4 cell lines we had samples that were treated with Cisplatin and there were control, and then for each cell line for each treatment type there were 3 replicates. This meant that it was difficult to decide which factors to select as the point of comparison. 

To help me decide, I plotted 2 different versions of the MDS plot, the first grouped the samples by the cell line and the second grouped the samples by the treatment type. Based on the plots it was very clear that the sampled clustered very well when it came to the cell line, but not much different when it came to the treatment type. Which I found to be very peculiar. 

Therefore, to study the effect of treatment with Cisplatin vs control, I restricted our data, to only one of the cell lines which in this case was the H1573 cell line. This is because based on the MDS plot we could see that it is the cell line with the greatest difference between the two treatment types.

## Issues with Gene Differential Expression and Genes of Interest

### Threshold Inconsistencies
When coming to perform gene differential expression on my data, I faced an issue where the 0.05 standard threshold cutoff produced too many results, around 11000 genes to be precise. To add onto to the confusion, the original study had also used a threshold cutoff of 0.05, and obtained only 705 Differentialy Expressed Genes (DEGs). To ensure that my results actually represented only the DEGs that were significantly expressed I had to set my threshold to be 0.00006, which is 900 times more strict. 

### Genes of Interest

For this experiment there was one primary gene of interest and that was the Suppressor of Cytokine Signaling 1 (SOCS1) gene. This is because overexpression of the SOCS1 gene has been shown to be directly correlated with the poor survival of lung cancer. 

However, I faced a weird issue because unlike the expected result which was upregulation of the SOCS1 gene, after gene differential expression, I was shocked to find that the SOCS1 gene was downregulated. This is MA plot showing the output of the gene differential expression:

![Gene Differential Expression Output](https://github.com/bcb420-2024/Mogtaba_Alim/assets/72945428/82cb3cc0-5054-4fcc-98ff-a4962d2c41b0)

## Interpretation 

For my experiment because we had restricted it to only the H1573 cell line and we were comparing the treatment vs control for Cisplatin, we had created a very niche problem statement to tackle and do differential gene expression as well as gene enrichment analysis for. This meant that it was very hard to find literature that had our intended experiment as part of the study. This made it difficult to analyse the value of our results. Fortunately, the output pathways that were upregulated in our experiment had been the subject of several independent studies, so searching using the geneset names and the problem statement meant that we were able to find related literature.




