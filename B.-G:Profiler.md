# Objective
 * Analyze a list of genes using G:profiler. 
 * Explore G:profiler thoroughly and become acquainted with the tool.  

# Duration
 * **Estimate**: 1.5 hours
 * **Actual**: 2 hour

# Work Done
## Visited the G:profiler website and explored it
### The following is a picture of the website and what you can expect to see.
<img width="1000" alt="image" src="https://github.com/bcb420-2024/Mogtaba_Alim/assets/72945428/4d4cce80-b4bd-4d30-a673-2bc2226fbc61">

### Gene Input
The genes that we would be analyzing were obtained from [here](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt). 
The genes were in the following format:

<img width="182" alt="image" src="https://github.com/bcb420-2024/Mogtaba_Alim/assets/72945428/00dfc350-cf0c-4b1e-87e6-1b1966e5ec1f">
This made it easy to just copy paste the gene into the input box seen in the image above. 

## Parameter modification
In the instructions for this piece of work we were provided with a recommended set of parameters to ensure the best possible output. 
### Advanced Options
Modified the Significance threshold option to be: Benjamini hochberg FDR. This is because this the option that represents multi hypothesis testing. 
### Data Sources
Modified the data sources for the analysis to be the followingL 
    * Reactome
    * Go biologoical process
    * Wiki pathways. 

## Query Issues

When I ran the query I had an issue where 9 of the genes were ambiguous, meaning that there were multiple names for the same gene. The following list is the list of genes that had this issue:
* NCF1B
* FOXP3
* HLA-DQA1
* CSF2RA
* P2RY8
* NAPSB
* ADAM6
* SIGLEC5
* CSAG3

To address this issue I selected the gene name that had the highest number of GO annotations and then I re-ran the query. 
## Results
This was the result for the query:
<img width="1092" alt="image" src="https://github.com/bcb420-2024/Mogtaba_Alim/assets/72945428/90c45810-f83a-43f9-a241-ea7c118a6a84">

## Exploration
In this section we explored the results and analyzed it and provided our answer to a few questions. 
### What is the top term returned in each data source?
* For Reactome the top result was Immune System
* The top result for Go biological process was immune system process
* For Wiki pathways the top result was Allograft rejection

### How many genes are in each of the above genesets returned?
* For Reactome the Immune System geneset contained 2052 genes
* In Go biological process the immune system process geneset contained 2776 genes
* Finally for Wiki pathways the Allograft rejection geneset contained 88 genes

### How many genes from our query are found in the above genesets?
* For Reactome the Immune System geneset contained 222 genes that were in our query
* In Go biological process the immune system process geneset contained 290 genes that were in our query
* Finally for Wiki pathways the Allograft rejection geneset contained 32 genes that were in our query

### Change g:profiler settings to limit the size of the returned genesets. Did that change the results?
For this modification we limited the geneset sizes to be between 5 and 200 genes in size. 

We saw that this changed the results in our case. This is because from our previous results we know that the top geneset for Reactome and Go bilogical pathways datasources have 222 and 290 genes respectively. This means that they are both outside our set range, meaning that they are no longer part of our results. 

These are the new top results of our query after we restricted the size of the genesets:
* For Reactome the top result was "Immunoregulatory interactions between a Lymphoid and a non-Lymphoid" with 181 genes in the geneset
* The top result for Go biological process was "antigen processing and presentation" with 115 genes in the geneset 
* For Wiki pathways the top result was Allograft rejection which remained unchanged

### Which of the 4 ovarian cancer expression subtypes do you think this list represents?

There are 4 ovarian cancer expression subtypes that are used in the majority of nomenclatures. These are:
        * Mesenchymal
        * Proliferative
        * Immunoreactive
        * differentiated

Looking at the results of our query we can see that many of the genesets are related to immune response, and this was also evidenced by the top queries of our results seen previously. This would lead us to the conclusion that the lists most likely represents the Immunoreactive ovarian cancer expression subtype. 

