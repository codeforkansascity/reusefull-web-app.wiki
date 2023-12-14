* Build and Package
  * Push to git
    * Kicks off build
    * Packages and creates a docker container
* Deploy
  * Log on to Linux server on EC2 instance
  * Stop docker instance
  * Remove docker instance
  * Download docker instance from github
    * Uses the reusefull-deployer github Personal Access Token (PAT)
  * Start the docker instance
