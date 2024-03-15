The following highlights the current architecture:

![image](https://github.com/CapgeminiInventUK/donate-to-educate-frontend/assets/12086879/92e8dbfe-ca5b-47e9-a092-4c5fa059d157)

## Components
* React Application hosted by AWS Amplify
* Pinpoint for analytics from the React application
* Appsync as the API/GraphQL
    * Built in Elasticache
    * WAF rules
    * Cloudwatch integration
* Cognito functioning as auth for the application and appsync api
* Lambda resolver to convert graphql requests into actions against the DB
* MongoDB Database
* Mongo triggers based on events which trigger off emails via SES
    * SNS and SQS to handle SES notifications via the Bounce, Complaint and Delivery events
* EventBridge cron to run a lambda to scrap school data
