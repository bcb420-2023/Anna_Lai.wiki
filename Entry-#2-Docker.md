# Entry #2 Docker

## Objective
The objective of this entry is to set up a workflow for running an RNotebook on the Docker container. The repo can be found [here](https://github.com/bcb420-2023/Anna_Lai/tree/main/Docker%20set%20up). 

Start: January 20, 2023; End: March 07, 2023

Time estimated: 5 Hours; The actual time needed: 3.5 Hours

## Steps
- Launch the Docker image from last time. Add the two libraries to the docker image based on [bcb420-base-image](https://hub.docker.com/r/risserlin/bcb420-base-image)
. [DESeq2](https://bioconductor.org/packages/release/bioc/html/DESeq2.html) and 
[pheatmap](https://cran.r-project.org/web/packages/pheatmap/pheatmap.pdf).
- `docker pull risserlin/bcb420-base-image`. The image is `4.95` GB. Tag latest applied automatically (winter 2023 version). At this stage, the docker image can be viewed inside Docker Desktop. 
- `docker build - < bcb420.dockerfile`
- Create a simple RNotebook in the Docker container built from the image. 
- `docker tag {docker image id} laianna_bcb420`, deleted the initial docker image and replaced with laianna_bcb420. 
- `docker run -e PASSWORD=password -v "$(pwd)" -p 8787:8787 laianna_bcb420:latest`, name of the container is randomly generated, the username is default `rstudio`. 
- Push the docker file and the RNotebook on GitHub. 
- Start using RStudio on the web browser. Complete the 4 tasks specified on the assignment detail page. 

## Results 
- Working Dockerfile and docker container. 

## References
[General Course Preparation Material](https://bcb420-2023.github.io/General_course_prep/journal.html#estimate-duration) on GitHub
Course lectures by Professor R. Isserlin