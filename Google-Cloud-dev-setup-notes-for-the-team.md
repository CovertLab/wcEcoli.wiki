* Install the `gcloud` SDK, which contains the `gcloud`, `gsutil`, and other command line tools.
  * add this to your bash profile along with the `gcloud` PATH setup:

        export CLOUDSDK_PYTHON=$(pyenv shell 2.7.16; pyenv which python)

  * set your credentials: `gcloud auth login`
  * set your project
* Create a Docker ID [on their website](https://www.docker.com/)
* Install Docker
  * Download Docker Desktop https://www.docker.com/products/docker-desktop
      or Docker Engine? https://www.docker.com/products/docker-engine
  * Log in to your Docker ID from the Docker client
      * alternatively? `docker login`
  * Set up shell completion for Docker
      https://docs.docker.com/docker-for-mac/
* (Optional) Try the [Cloud Code plug-in for IntelliJ](https://cloud.google.com/intellij/)
