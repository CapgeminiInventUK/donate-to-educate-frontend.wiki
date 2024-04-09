If there are changes within a repo you will need to deploy that repo. Do not tag if there are no changes.

## Deploying FE change
- Tag by incrementing the version
- Add new version to terraform. In instances/prod in the autovars.
- Deploy main of terraform using the prod pipeline

## Deploy BE change
- Tag by incrementing the version
- Run prod pipeline for the BE repo (this will place files in S3 folder for terraform to pick up)
- Add new version to terraform. In instances/prod in the autovars.
- Deploy main of terraform using the prod pipeline

## Deploy terraform change
- Run the prod pipeline for the main branch

See: https://capgemini-my.sharepoint.com/:v:/p/ryan_b_smith/ETkGZE3efj9LvweOfMcf1DcB9i3kTxIXtZzvZPeUnwGPcw?referrer=Teams.TEAMS-ELECTRON&referrerScenario=MeetingChicletGetLink.view.view