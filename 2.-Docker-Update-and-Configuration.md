# Objective
 * Update Docker in my intel mac, and configure the course image. 

# Estimated Duration
 * 1 hour

# Work Done
## Update Docker in Mac
 * Deleted old version of docker as it was causing some issues when working with it. 
 * Installed latest version of docker of mac intel. 
## Error in running docker on Mac Intel
 * Even after updating my Docker instance I was running through issues related to updating my Macs OS. 
## Switch setup to Windows PC
 * Downloaded the desktop app for windows
 * Installed and ran the docker desktop app, giving the appropriate permissions
 * In my terminal in the code directory for BCB420 I ran: `docker pull risserlin/bcb420-base-image`
 * Then I ran the following command to run the container: `docker run -e PASSWORD=changeit --rm  -v ${PWD}:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2024`
 * I then opened localhost 8787, where I found the rstudio login page. 
 * After logging in and getting access to rstudio I proceeded to create an R markdown. 
 * Which I was then able to save and I closed the container. 