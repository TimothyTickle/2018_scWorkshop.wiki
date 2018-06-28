# 2018_scWorkshop

[Participant Connection Info](participant_connection_info)

## Docker Container
All practicals in this workshop can be ran in the following docker instance.
[https://hub.docker.com/r/trinityctat/2018_bern](https://hub.docker.com/r/trinityctat/2018_bern) . The easiest way to use this container is to install [Docker](https://www.docker.com/community-edition) on your machine and pull the instance with the command docker pull trinityctat/2018_bern:latest

Data can be found [Here](https://data.broadinstitute.org/Trinity/RNASEQ_WORKSHOP/bern_sc_workshop_2018.tar.gz) . You will need to uncompress it to use it in the practicals.

To start the docker instance you have to map the image to your browser. Here is an example command; after this command go in your browser and access [http://localhost:10000](http://localhost:10000) (user and password are both "training").

docker run --rm -ti -v /path/local/data/bern_sc_workshop_2018:/home/training -p 10000:8787 trinityctat/2018_bern:latest

## Agenda
For more detail please click on links or go to this repo's wiki.

### **Day 1**
####  9:15 [Welcome and Introductions](https://docs.google.com/presentation/d/1N-smXWxZg70WHdXEyaSkF_zIMjwjeeLZ0xGMpbyuRZ0/edit#slide=id.p)
####  9:30 [What is scRNA-Seq and how it compares to population](https://docs.google.com/presentation/d/1Ko57xMcJ2iuqnOcQ9MQnWZptq0LgeX3BgyPsNFE0AXQ/edit#slide=id.g3d20eca7d9_0_346)
#### 10:30 Break
#### 11:00 [What is scRNA-Seq and how it compares to population, continued](https://docs.google.com/presentation/d/1Ko57xMcJ2iuqnOcQ9MQnWZptq0LgeX3BgyPsNFE0AXQ/edit#slide=id.g3d20eca7d9_0_346)
#### 11:30 [Intro to R and RStudio](https://github.com/TimothyTickle/2018_scWorkshop/blob/master/practicals/intro_to_r/intro_to_r.Rpres)
#### 12:00 Lunch
#### 13:00 [Intro to R and RStudio, cont](https://github.com/TimothyTickle/2018_scWorkshop/blob/master/practicals/intro_to_r/intro_to_r.Rpres)
#### 13:30 Presentation: [Single Cell QC Metrics](https://docs.google.com/presentation/d/1U1cdEDwovqUOjcOb2pW4aicEs90RyEbTDOrvOT9OsDk/edit#slide=id.g3d2d724307_0_706)
#### 15:00 Break
#### 15:30 Practical: [Single Cell QC Metrics](https://github.com/TimothyTickle/2018_scWorkshop/blob/master/practicals/single_cell_qc_metrics.Rmd)
#### 16:30 Wrap-up questions


### Day 2
#### 9:15 Practical continued: [Single Cell QC Metrics](https://github.com/TimothyTickle/2018_scWorkshop/blob/master/practicals/single_cell_qc_metrics.Rmd)
####  9:45 Review and questions
#### 10:00 Presentation: [Clustering and Differential Expression](https://docs.google.com/presentation/d/1ywadH2XFagC6L5dAc3F3oBe3N1q685VAtlTZnedou2w/edit#slide=id.p)
#### 11:00 Coffee Break
#### 11:30 Practical: [Clustering and Differential Expression](https://github.com/TimothyTickle/2018_scWorkshop/blob/master/practicals/clustering_differential_expression.Rmd)
#### 12:00 Lunch
#### 13:00 Practical: [Clustering and Differential Expression continued](https://github.com/TimothyTickle/2018_scWorkshop/blob/master/practicals/clustering_differential_expression.Rmd)
#### 13:30 Presentation: [Trajectories](https://docs.google.com/presentation/d/1QB8Sk0dJUMRgY1h0BrsBKfdPm513OPX4RAStxuJ8lNs/edit#slide=id.g3d31b7bbd3_0_97)
#### 14:00 Practical: [Trajectories](https://github.com/kstreet13/slingshot/blob/master/vignettes/slingshot.Rmd)
#### 14:45 Break
#### 14:30 Presentation: [Emerging trends and Projects in the scGenomics Community](https://docs.google.com/presentation/d/1nlu6qzqbnvmSqrB2ofb4eX5EKk2avhT42bY2WU3avYU/edit#slide=id.g3a375d3497_0_497)
#### 15:30 Demo: Collaborative Spaces for scRNA-Seq
#### 16:00 Wrap up questions
#### 16:30 Practical: Uploading Studies in the scPortal