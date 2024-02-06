# Objective
 * Select an RNA SEQ dataset that I will use for all my analysis in this coure. 
 * Investigate websites GEO, Recount2 etc. to look at the different types of websites. 

# Duration
 * **Estimate**: 1.5 hours
 * **Actual**: 3 hours

# Dataset type 
For the dataset type I wanted to select a dataset with oncological impact. This is because my current research has to do greatly with cancer diagnosis, prognosis as well as cancer drug response and resistance biomarker discovery. 
There are 3 types of cancer that I was most interested in exploring datasets for, these are:
## Non-small Cell Lung Cancer (NSCLC)
## Gliblastoma Multiforme (GBM)
## Low Grade Gliomas (LGG)

# Work Done
## Watched the instruction lectures on dataset selection. 
 * In the lectures the instructor shows us the how to go about selecting our dataset. 
 * We get to see the important insights when it comes to ensuring the dataset that we select is not only viable but is in a good state for our analysis.
 * The example we see is using GEO, and the dataset was on Ovarian Cancer. 
 * The lectures provided a guideline on how to modify your search to ensure that the results fit the description needed for our experiments and the course. 
## GEO Search
### Filtering results
 1. Restrict the search results to only be in the last year
 2. Modify the study type to be: **Expression profiling by high throughput sequencing** .
 3. Choose the organism type **Homo Sapiens**
 4. Filter to ensure only results with supplementary files are included.
 5. Modify the supplementary files settings to include TXT files

Initially when searching for NSCLC datasets without any of the above filters I received 21648 results. After filtering for only datasets in the past year this dropped down to 2024, this number went down further to 125 when specifying the study type, and finally down to 99 after specifying the species be Homo Sapiens. 
Applying the same search and filtering process for LGG and GBM yielded a similar process. 

I faced quite a hard time doing this search because even though I had set the filter to be only for homo sapiens, my results had many experiments that were focused on other species such as mice. 

## Dataset Choice
### Title: **Molecular mechanisms associated with cis-platin intrinsic resistance in early drug-tolerant persister cells of lung adenocarcinoma cell lines**
### Summary
"To investigate the mechanism associated with cis-platin intrinsic resistance, we established a model of early drug-tolerant persister cells by exposing lung adenocarcinoma cell lines to the drug for 24 h. Then, we analyzed the transcriptome using RNA-seq from 4 different lung adenocarcinoma cell lines."

| GEO ID and link| Dataset Name| Study | Samples |
|----------|----------|----------|----------|
|[GSE213102](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE213102)|Molecular mechanisms associated with cis-platin intrinsic resistance in early drug-tolerant persister cells of lung adenocarcinoma cell lines|Chavez-Dominguez R, Aguilar-Cazares D, Perez-Medina M, Avila-Rios S et al. Transcriptional signature of early cisplatin drug-tolerant persister cells in lung adenocarcinoma. Front Oncol 2023;13:1208403. PMID: [37916165](https://www.ncbi.nlm.nih.gov/pubmed/37916165)|24|