# CICD-Showcase


## Overview

This GitLab CI/CD pipeline is for a Docker Compose–based microservice stack called ingest8. The pipeline has two stages: build and deploy. Each service (server, worker, stunnel, export) has its own job, which keeps the workflow modular. Build jobs run automatically and produce Docker images. Deploy jobs are manual, allowing selective rollouts of individual services from a single docker-compose.yml file. This prevents unnecessary redeployments and makes production safer.

## Build Stage

The build stage creates Docker images for each service and pushes them to the GitLab Container Registry. Images are tagged by version, making them immutable and easy to track. For example, the ingest8_export image was built successfully, while the other services remain available for execution. This setup keeps builds isolated and shortens feedback loops.

## Deploy Stage

The deploy stage reuses the same docker-compose.yml file and service overrides. Each deploy job is tied to one service, so it’s possible to redeploy only what has changed instead of the entire stack. All deploys are manual triggers. This ensures production changes are controlled and approved before rollout.

## GitLab Runners

Shell runners are used instead of Docker-in-Docker. These run on dedicated servers with Docker installed, so jobs can call docker and docker-compose directly. This avoids the networking and performance issues that come with nested Docker setups. Jobs are tagged (docker, prod) so the right runner executes the right task.

## GitLab Variables

Sensitive information like registry credentials, environment configs, and certificates are stored in GitLab CI/CD variables. These are masked, protected, and scoped to environments (staging, production). Jobs pull variables at runtime, so secrets are not hardcoded into the .gitlab-ci.yml.

## Pipeline Cleanliness

To avoid duplication, the pipeline uses GitLab CI templates. Common logic such as Docker build steps, registry login, and Compose deploy commands are written once in reusable templates. Each service job extends these templates, so updates only need to be made in one place. This keeps the pipeline concise, reduces copy-paste errors, and makes it easier to maintain as the stack grows.
