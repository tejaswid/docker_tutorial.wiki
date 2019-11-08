This is a tutorial on Docker for beginners who plan to use Docker in their development workflow.
This document is not for those who want to use it to deploy their applications in production.

For example, you are a student working on a course project, depending on some python libraries and are sharing a common computer with other students.
You want to keep your code and programming environment contained and do not want to effect the work of other students by installing libraries that may break their code. 
If so, then this document is for you.

**Disclaimer:**  
I made this guide while I was learning Docker myself.
If you find any errors please point them out to me.

## Table of Contents
* [Home](./Home)  
* [Introduction](./Introduction/#intro)
  - [What is Docker?](./Introduction/#what)
  - [Scenarios of Usage](./Introduction/#scenarios)
    + [Scenario 1 - Only local development](./Introduction/#sce1)
    + [Scenario 2 - Development on a remote machine with no admin privileges](./Introduction/#sce2)
  - [Workflows](./Introduction/#workflow)
    + [Workflow 1 - Developing locally and deploying on a remote](./Introduction/#wf1)
    + [Workflow 2 - Developing inside a Docker Container](./Introduction/#wf2)  
* [Installing Docker](./Installing-Docker/#install)  
  - [Installation](./Installing-Docker/#inst)
  - [Using Docker without root access](./Installing-Docker/#noroot)  
* [Docker Basics](./Docker-Basics/#understand)  
  - [Images](./Docker-Basics/#images)
  - [Containers](./Docker-Basics/#containers)  
  - [Volumes and Bind Mounts](./Docker-Basics/#volumes)  
* [Detailed workflows](./Detailed-Workflows/#wfdet)  
  - [Workflow 2 in detail - Developing inside a Docker Container](./Detailed-Workflows/#wf2det)
  - [Workflow 1 in detail - Developing locally and deploying on a remote](./Detailed-Workflows/#wf1det)