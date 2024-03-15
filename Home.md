# Overview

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