# Objective
 * Select an annotation dataset that provides additional information and context related to genes. 

# Duration
 * **Estimate**: 1.5 hours
 * **Actual**: 2 hour

# Work Done
## What sort of data is it? What sort of information does it offer us?

The catalog contains quantitative summaries of SNP-trait associations from peer-reviewed studies, along with metadata about the studies and the SNPs. For each association, it provides the SNP identifier, the trait studied, statistical measures of the association (e.g., P-value, odds ratio), the alleles involved, and information such as the gene(s) near the SNP, sample size, and population demographics of the study.

The following are different types of information that you can obtain from the GWAS Catalog:

### SNP-Trait Associations

 * Associated SNPs: Identifies specific genetic variants associated with traits or diseases that are located within or near the gene of interest.
 * Traits/Diseases: Lists the traits or diseases linked to genetic variants in the gene.

### Statistical Data

 * P-values: Indicates the statistical significance of the association between the SNP and the trait/disease.
 * Odds Ratios/Beta Coefficients: Provides measures of the effect size of the association, which can suggest the magnitude of the genetic variant's impact on the trait/disease risk or severity.
 * Alleles and Genotypes: Information about the risk alleles or genotypes associated with the trait or disease.

### Study Information

 * Study References: Access to the publication(s) that reported the association, including authors, journal, and publication date.
 * Sample Size and Ancestry: Details about the cohort used in the study, including the number of participants and their genetic ancestry, which can be crucial for understanding the context of the genetic association.

### Functional Annotations

 * Gene Functions: Insights into the known functions of the gene, which may help in understanding how genetic variants might influence the trait or disease.
 * Biological Pathways: Information on the biological pathways the gene is involved in, providing a context for the gene's role in specific physiological or pathological processes.

## When and where was it published? Was it published?
The GWAS Catalog was initially launched in 2008 by the National Human Genome Research Institute (NHGRI) and the European Bioinformatics Institute (EMBL-EBI).
## Is this annotation set updated regularly or is it a static source?
It is dynamically updated, with new entries added as soon as new GWAS findings are published and curated. This ensures that the database reflects the most current research findings. All published genome-wide association (GWA) studies meeting their criteria are located through literature searches and evaluated by a team of curators. These experts gather information on the described traits, significant associations between SNPs and traits, and details on the study samples. Their goal is to curate qualifying studies within 1 to 2 months of their publication, although the timing may vary depending on the availability of the literature. Updates to the data are conducted on a weekly basis. Furthermore, submissions of unpublished GWAS data have been accepted since 2020.
## Where can I find this data? (link to the download web address or ftp site or publication where it can be found)
The GWAS Catalog data is accessible online through the EMBL-EBI website. You can download the dataset from https://www.ebi.ac.uk/gwas/docs/downloads. This page provides comprehensive data downloads in various formats.
## How is the data formatted and released? Does it exist in some sort of standard file format?
The GWAS Catalog releases data in several formats, including TSV (tab-separated values), CSV (comma-separated values), and JSON, catering to different user needs and computational analyses. 
## What identifiers are associated with these annotations?
 * Gene Identifiers: GWAS allows you to search by gene eg: CTCF. This returns a gene page as well as associations of that gene. The gene page contains all mapped associations to that gene, as well as other metadata information related to that gene. 
 * SNP Identifiers: Genetic variants are identified using rsIDs, which are stable, unique identifiers assigned by the dbSNP database.
 * Study Identifiers: References to the scientific literature that reports the associations are provided using PubMed IDs, enabling users to easily locate and access the original articles.
 * Trait Identifiers: You can search using any drug response, phenotype, disease or measurement.