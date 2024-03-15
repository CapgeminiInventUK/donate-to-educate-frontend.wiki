# Overview

[![.github/workflows/deploy.yml](https://github.com/CapgeminiInventUK/donate-to-educate-frontend/actions/workflows/deploy.yml/badge.svg)](https://github.com/CapgeminiInventUK/donate-to-educate-frontend/actions/workflows/deploy.yml)

[![.github/workflows/deploy.yml](https://github.com/CapgeminiInventUK/donate-to-educate-backend/actions/workflows/deploy.yml/badge.svg)](https://github.com/CapgeminiInventUK/donate-to-educate-backend/actions/workflows/deploy.yml)

[![Terraform](https://github.com/CapgeminiInventUK/donate-to-educate-terraform/actions/workflows/terraform.yml/badge.svg)](https://github.com/CapgeminiInventUK/donate-to-educate-terraform/actions/workflows/terraform.yml)

Capgemini and Donate to Educate are working in partnership to produce a site with a few aims.
* Help alleviate education poverty
    * Ensure kids have the items they need to be able to thrive within school
* Help the environment
    * Reusing existing items will reduce demand and help the environment
* Provide an umbrella service for all schools
    * Build a service which all schools can use to provide this functionality but by taking the load off the school.   

## Technology stack
* FE - React, TypeScript, SCSS, Vite
* BE - TypeScript, MongoDB, AWS
* IaC - Terraform
* Automation - Selenium, Java

## Trello
We use trello to organise tickets [Trello](https://trello.com/b/8yRTmZEv/donate-to-educate)

## Figma
We use figma to create the designs [Figma](https://www.figma.com/file/CkrBbFX2QQqIv0jdjOd4IR/Donate-to-Educate-%2F-Prototype?node-id=7108%3A147763&mode=dev)

## Repos
We have the following repos within github:
- [Frontend](https://github.com/CapgeminiInventUK/donate-to-educate-frontend)
- [Backend](https://github.com/CapgeminiInventUK/donate-to-educate-backend)
- [Terraform](https://github.com/CapgeminiInventUK/donate-to-educate-terraform)
- [Automation](https://github.com/CapgeminiInventUK/donate-to-educate-automation)

Site Urls:
- [Dev](https://develop.d15pp7lsn731dp.amplifyapp.com)
- [Prod](https://www.donatetoeducate.org.uk/)

## Frontend
You will need to populate your .env files with the relevant values before starting. Speak to Ryan or Jake for these.

Once code is merged into the frontend there is a github pipeline that just checks that it builds.
In parallel to this there is a build job kicked on in AWS Amplify to actually build it and deploy.

## Backend
Currently this cannot be run locally however, you can either write tests to check your code or deploy it (Preferably the former)

Once code is merged a pipeline runs which then puts compiled assets into an s3 folder. And then triggers the terraform pipeline to deploy any of the changes.

## Terraform
Once code is merged a pipeline runs to deploy any of the changes.

## Automation
Speak to Stephen Kam to get involved in automation