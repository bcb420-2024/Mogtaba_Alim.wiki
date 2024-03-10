# Objective
 * Select an RNA SEQ dataset that I will use for all my analysis in this course. 
 * Identify the experiment that should be a differential expression experiment
 * Download the rawcounts dataset.
 * Standardize the naming of gene identifiers to be in HGNC HUGO nomenclature. 
 * Filter the dataset, to remove duplicates, genes with low count per million. 
 * Normalize the data. 
 * Plot the normalized dataset. 

# Duration
 * **Estimate**: 20 hours
 * **Actual**: 35 hours

# Dataset Selection
The dataset that we are investigating is consolidated from a GEO (Gene Expression Omnibus) series [GSE213102](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE213102).  The title of this study is `Molecular mechanisms associated with cis-platin intrinsic resistance in early drug-tolerant persister cells of lung adenocarcinoma cell lines`. 

Cisplatin is drug used in cancer treatment, and resistance to it is the primary cause for the failure of treatment in lung adenocarcinoma. The cause for this resistance are Drug-tolerant-perisitor (DTP) cells, which can survive the treatment and act as a bank for the emergence of other similarly resistant cells. This experiment  investigates the early changes to the DTP cells when exposed to Cisplatin, and  trys to establish gene expression signatures associated with the emergence of these
cells in lung adenocarcinoma. 

I'm very interested in this experiment because it relates to the work I currently do as a researcher. Where in my lab one of the main focuses is pharmacogenomics,  which is the study of how drugs affects cells, and particularly cancer cells. I am currently working on creating machine learning models that try and predict cancer prognosis in Non-small Cell Lung Cancer(NSCLC), and so understanding the root cause for the emergence of drug resistant cells, is very important for me. 

# Data Download and Loading
## Dataset in GEO
Initially I had downloaded the dataset from the [GSE213102](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE213102). The data met all the standards. This included but not limited:
 * Being differential Data
 * Less than a year old
 * Had an accompanying publication detailing the experiment.
 * Multiple samples with multiple replicates. 
The dataset I download had 58735 genes, with 24 samples. The samples were divided as such: 4 Cells lines A549, H1299, H1573 and 3B1A, where each cell line had a control sample and a treated sample. For each of these there were 3 replicates, giving us 6 samples per cell line. 
## Issues with dataset
Even though the dataset had all the characteristics that were needed it did not have gene identifiers in the counts file. I had assumed that the gene identifiers would be in the series matrix or in one of the other files with the series ID, however that was not the case. 

The dataset along with all supplementary files did not contain any information about gene identifiers. I tried to download the complete genome using the accession number for the genome ch38, and try and map it to the expression counts. However, I was not able to identify which genes they had selected for the experiment and what the conditions were, as they were not mentioned. At this point I was very unsure on what the next steps might be, and I believed that I would have to start all over from the beginning with a different dataset. 

I reached out the course instructor Ruth Isserlin about my issue and she was also very surprised to find that there were no gene identifiers anywhere whatsoever. Fortunately, she informed me that the authors had submitted the dataset to be analyzed with Geo2R, which has a new feature that allows you to download the dataset that was uploaded for analysis. 

The dataset that was uploaded to Geo2R had an accompanying annotations file which had the gene identifiers. 
## Alternate download
After getting access to the dataset from Geo2R I downloaded and loaded the data into my R markdown. On analysis of the data I realized that the data from Geo2R was different than that in the GEO website. Firstly, the number of genes in the dataset was almost 20k less where the original dataset had 58735, the updated dataset had only 39376 genes. Secondly, unlike the original dataset where each cell line had 6 samples, where 2 were treated and two were control with 3 replicates for each, in this dataset there were only 2 replicates for each type of treatment for the 3B1A cell line. This meant that instead of 24 samples we only had 22 samples. 

# Dataset Filtering and Standardization
## Duplicate removal
I checked the dataset to see if there were any duplicates in our dataset, however, there were no duplicates in our dataset, so we did not need to alter the dataset in that regards. 

## Low Count Per Million (CPM) Expressions
As part of our filtering we removed gene expressions with low CPM. This is so it does not affect the quality of the data or skew it. The threshold that we had was a minimum of 1 cpm and a combined cpm of 2 for all the samples. 

This filtering decreased the number of genes that we had by 20324 genes, where we went from 39376 genes to 19052 genes. 

## Gene Identifier HGNC Standardization

The dataset from Geo2R had an annotation file. In the annotation file there was already a mapping of gene identifiers to HUGO Symbols. I first mapped the gene identifiers to HUGO Symbols, then I checked if any of the gene identifiers was not mapped to a HUGO Symbol, by setting these row names to NA. After that I checked the number of rows where the row name was NA, and it was 0, meaning that no genes were unmapped to a HUGO Symbol. 

## Data Visualization Post Filtering

After filtering I visualized the data by displaying the general statistics for each of the samples including total counts, mean counts, median counts, standard deviation counts, and the variance. 

I then plotted the box plot of the samples with the log2 TPM, as well as the density plot. 

## Outlier Detection

From our graphs, especially the box plot I were able to clearly identify outliers in our samples. These outliers were greatly visible and abundant for the samples that are treated with CDDP. Where we see many outliers for these samples.

Although we had many outliers in these samples I did not be remove them, this is because on analysis of the paper there did not seem to be any experimental issues or shortcomings described, therefore I was not able to conclude that the outliers were not part of the actual experimental data and that they are due to issues in the experimental procedure.

## Coverage

Based on our filtering we are left with 19052 genes from our original counts data. This gives us a coverage of 34.385%

# Normalization

## TMM

For this dataset I used the Trimmed Mean of M-values (TMM) method to normalize the data. This is because this method corrects for situations where the presence of highly expressed genes in one sample can disproportionately affect the overall library size, leading to misleading comparisons across samples.

By trimming or ignoring the most extreme M-values (log-ratios of expression), TMM normalization minimizes the influence of outliers or genes with extreme expression differences. 

## Visualization

I visualized the dataset using 4 plots. The first plot was the Multidimension Scaling which is a data analysis technique that is used to represent the closeness in relationship of two objects. What it does is allow us to represent the similarity or disimilarity of objects in our data. The second and third plots that I used were the ones used previously which were the Boxplot and the Density Plot. 

The fourth plot I used was the dispersion plot, specifically the biological coefficent of variation. This plots allows us to the describe the different between our mean and our variance. This plot contained three types of dispersion, the first was tagwise dispersion which calculates the dispersion for each gene individually, and the second was common dispersion which is a combined measure of dispersion for all the genes and the last type was the trend dispersion, which was estimating gene-specific dispersion that is moderated towards a trend based on the average expression levels of genes.

The last plot that I used to visualize the data was Mean-Variance Plot, which allows us to measure the change in the variance of a dataset with respect to mean. 
 