# Objective
 * Conduct non-thresholded gene set enrichment analysis using the ranked set of genes from Assignment #2. 
 * Using the results from the non-thresholded gene set enrichment analysis visualize the results in Cytoscape.
 * Interpret and relate our results back to the initial data and question.

# Duration
 * **Estimate**: 30 hours
 * **Actual**: 50 hours

# Work Done
## Background
To familiarize the readers with the work that was previously done, I added a background section where I included the data processing and analysis that was done in assignments 1 and 2. 

The background section was comprised of the following sections:

 * Study Summary
 * The Data
 * Data Filtering
 * Normalization
 * Data Restriction
 * Differential Gene Expression
 * Thresholded over-representation Analysis

The purpose of this section is to provide a summary of the experiment as well as what we did in A1 and A2. It is also to relate the work done to what we intend to do in this experiment. I included figures and graphics that helped describe the data and the processing done in A1 and A2.

### Incorporating Previous Work 

As part of the assignment we have to use the outputs of the analyses that we had done in A1 and A2. In A2, when I had come to using the outputs of A1, I added a section where I reran all the code from A1 in A2. 

For this assignment we were provided with an example tutorial from an individual, on how to incorporate other notebooks in our notebook. The tutorial explained the concept of including child files into a main document and was called [Child Documents](https://yihui.org/knitr/demo/child/). However, using this turned out more troublesome than not.

Firstly, it would recompile A1 and A2, everytime I compiled, this made trying to compile the HTML take super long. Secondly, in A1 and A2, I have many graphs that I do not wish to compile as well as sections that were used to showcase a specific output. These outputs do not influence the final output of the assignments and so are not used in the next assignment, therefore, for me to be able to use it in a way that was not a hindrance, I would have to create copies of A1 and A2 in my A3 directory that had many chunks removed. 

So instead I opted to go with the method that I had used in A2. 

## Differential Expression Analysis

For the differential expression analysis, we were doing unthresholded gene set analysis and so I used the GSEA software. For the gene set list, I used the geneset list for April 2024 from the Bader Lab, not only because it was the recommended geneset but because it was curated from multiple sources and is updated monthly. The gene set was the GO Biological Pathways gene set, with no PFOCR which is another gene source, and also no IEA, meaning no genes that were inferred from electronic annotations. 

### Automating the process

As part of the assignment to develop the intuitions and follow the guidelines that scientist usually follow when it comes to working with large data sets, we had an optional task which was the automation of the GSEA analysis. 

I planned to automate the whole process this included downloading the required files, processing any files necassary, and then running the GSEA software. Furthermore, I wanted it to be so that any person who was using my repo could do the same with no added effort. 

When it came to the first two steps which were downloading and processing the data needed to run GSEA, I was able to do it with not some minor difficulties. However, when it came to running GSEA I faced a few major issues

Firstly, I was using my own docker container. This meant that it did not have GSEA pre-installed, which meant that I had to find a way to download the GSEA Jar into my docker container. This proved to be a rather difficult task because to download the GSEA Jar from the [GSEA Website](https://www.gsea-msigdb.org/gsea/index.jsp) you first needed to login. This meant that it was not possible for me to automatically download it from the website through R. 

To bypass this I tried to put the GSEA package on a google drive, and then download it from the drive through R. However, that didn't work as well because it required authentication, even if the file was publicly available. My last option, was to upload the zipped file of the package onto my Github, and then download it and unzip it through R. That seemed to work, as Github allows you to download files from publicly available repositories. However, when I came to run GSEA using the bash script, I would get `PERMISSION DENIED` error, meaning that I wasn't able to run the bash script, even though the file was the exact same replicate of the package downloaded from GSEA's website. Upon further investigation, it appeared that when I uploaded the file onto github the permission of the file are cleared and so when downloaded once more they no longer have any of the original permissions, meaning that we would not be able to run the bash files. 

Therefore, after all of this I opted to uploading the Jar file with the repo instead. Which seemed to work. 

## Enrichement Mapping with Cytoscape

### Issues with Using Cytoscape

When using Cytoscape for this project, I encountered many errors, that hindered my progress significantly. 

Firstly, when coming to add the specific applications from the app store in Cytoscape onto the application, the usual process is that if you open the app store website while the application is open in your desktop, you can automatically download new apps onto cytoscape. However, no matter what I did, the app store website would not recognize that my application was open, and would instead try to download the Jar file for the application to my desktop instead of onto the lab. This meant that I had to load in the applications onto to Cytoscape manually. 

Secondly, when coming to annotate graphs using AutoAnnotate, the application would only allow me to annotate one of the networks in the application only. This meant that if I were to accidentally annotate the wrong network, or have the wrong network open when I annotated, then I would have no way of annotating my actual network that I wanted to annotate. This issue persisted with me and I couldn't find any tutorial or instructions in the manual to explain why this happened. In the end I found the solution to be, was to close and relaunch the application if I wanted to annotate another network. 

## Finaly Analysis and Result Interpretation

### Interesting Output

I was quite surprised to see that my results for GSEA wwere quite different than my results for Over-Representation Analysis (ORA), even though I had ended up with relatively similar threshold cut-offs. 

### Dark Matter Analysis

The reason I chose to go with the Dark Matter analysis related to the `SOCS1` gene. The `SOCS1` gene, the suppressor of cytokine signalling 1 gene, and it was found to be of very high correlation between the differential expression of the gene and the differential sensitivity to CDDP, where low expression of the gene would be an indicator of Cisplatin effectiveness.

However, after conducting GSEA, I was shocked to see that `SOCS1` was not found in any of the top 20 most enriched pathways neither the positively or the negatively enriched. Therefore, I wanted to utilize the dark matter analysis to not only investigate the issue with `SOCS1` representation but also the representation of other significant genes.

