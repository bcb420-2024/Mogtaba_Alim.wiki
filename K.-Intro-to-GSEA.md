# Objective
 * Perform a GSEA preranked analysis 

# Duration
 * **Estimate**: 2 hours
 * **Actual**: 1.5 hours

# Work Done
## Application install
I decided for this experiment using GSEA, I would be using GSEA from inside the Docker container that I had created for the course, instead of using the one that is used by Bader Lab already. 

I followed the instructions from [CBW Workshop Chapter 5](https://risserlin.github.io/CBW_pathways_workshop_R_notebooks/run-gsea-from-within-r.html). 

## Installation errors
Firstly, following the instructions, we had the option to download our geneset manually and define the path to the gmt file, or we could use the provided script to automatically download the latest geneset gmt file. I tried to use the automatic technique but no matter what I did I would get an error saying that that the destination file was faulty. 

This meant that I had to download the latest gmt file manually. 

Secondly, the naming for the geneset files in the Bader lab website was different than in the guide. Where we were suppose to have two options under GOBP, with or without IEA, I found another condition which was or without PFOCR. At first I wasn't sure what to do, so I just went along with no PFOCR. This turned out to be the right choice, as an announcement was released that stated that PFOCR was a new datasource that they were experimenting with adding, and so to work with the standard gene set we had to not include PFOCR.

Lastly, when going to the GSEA website to download the application, the first option available was MacOS, which was what my system is so I downloaded it. However, when I came to define the jar file which was would be run by the R script, I couldn't find a bash file that ran the jar. Instead I had a desktop application. I tried providing the path to the application as the jar file, however, I would just get PERMISSION DENIDED ERRORS. I tried to changed the permissions of the application file, however, the error persisted. 

I was able to access the applications folders and found another executable file also with the name GSEA, and I provided that as the jar file, but that would stil give me the same permission denied error. 

Upon further investigation it turns out that I had downloaded the wrong file from the GSEA website, where I had downloaded the desktop application ZIP file for the application GUI to be ran from a MAC, instead of downloading the ZIP file for the java application that is required to run the application using the command line. 

## Post processing
### Explain the reasons for using each of the above parameters.
For the parameter `set_min`, the parameter defines the minimum size that we want for our genesets. We chose a minimum size of 15, because gene sets that are too small may not provide enough information to detect a signal or pattern, making it difficult to achieve statistical significance. This can also lead to overestimation of the effect size due to a small sample of genes.

For the parameter `set_max`, the parameter defines the maximum size that we want for our genesets. We chose a maximum size of 200, because very large gene sets might be too broad, encompassing diverse biological processes that dilute specific signals. They can also lead to lower sensitivity in detecting differential expression within the specific context of interest.

### What is the top gene set returned for the Mesenchymal sub type? 
`HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDBHALLMARK%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION`
#### What is its pvalue, ES, NES and FDR associated with it?
 * pvalue: 0.000
 * ES: 0.86477774
 * NES: 2.5465863
 * FDR: 0.000
#### How many genes in its leading edge?
145 Genes
#### What is the top gene associated with this geneset.
`FBN1`

### What is the top gene set returned for the Immunoreactive sub type? 
`HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDBHALLMARK%HALLMARK_INTERFERON_ALPHA_RESPONSE`
#### What is its pvalue, ES, NES and FDR associated with it?
 * pvalue: 0.000
 * ES: -0.8557666
 * NES: -2.9188979
 * FDR: 0.000
#### How many genes in its leading edge?
79 Genes
#### What is the top gene associated with this geneset.
`PROCR`

