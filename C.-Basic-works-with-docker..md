# Objective
 * Start familiarizing myself with docker. 
 * Learn to work with R packages and Rmds through docker. 

# Estimated Duration
 * 1 hour

# Work Done
## Container and Image creation
 * Initialized an empty dockerfile. 
 * Add standard course settings
  * Imported the settings already created in the course container, using bioc 3.18 and R v4.3.2. `FROM risserlin/bcb420-base-image:winter2024` 
 * Import and install the _DESeq2_ and _pheatmap_ packages to our images. Using the `RUN` with the following flags `R -e`, which allow us to run r code.
  * `RUN R -e 'BiocManager::install(c("DESeq2"))'`
  * `RUN R -e 'install.packages(c("pheatmap"))'`
 * Complete the image building.
  * `docker build -t homework1 .`
  * This builds the docker image, calling it _homework1_, using the docker file in the current directory.
## Running Container and R Studio
 * Similar to what we did in the docker initialization guide we run the following code to create an instance of our container:
  * `docker run -e PASSWORD=hello123  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 homework1`
  * Here we see that we are running our homework1 container to localhost:8787. 
  * We are also setting it up so that anything we save to our projects directory in R studio is saved to our current working criteria.
 * Open `http://localhost:8787/` where we find our R Studio login page. We enter our username:_rstudio_ and our password set above:_hello123_. This opens up an R Studio terminal. 
 * We create an R markdown file which we call homework1.
## Compute Fold Change for Protein
 * Load the _DESeq2_ and _pheatmap_ packages.
 * Create a 5 by 10 matrix of random integers from 1 to 1000
 * Define column names as cond1, cond2, cond3, cond4, cond5, ctrl1, ctrl2, ctrl3, ctrl4, ctrl5
 * Define row names as gene1, gene2, gene3 ...
 * Compute the fold change for each gene.
