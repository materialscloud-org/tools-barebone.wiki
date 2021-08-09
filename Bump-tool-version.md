# Instructions on how to release a new version of a tool

* Update the version in the `__init__.py` file
* After merging the changes, create a new tag and push it to the GitHub repository
* When set, the CI workflow `dockerhub.yml` will build and push the image to Docker Hub
* If applicable, upload the new package on PyPi (see [[here|PyPiInstructions]] for instructions)
