# Heroku Account

Our [Improovy Heroku Account](https://dashboard.heroku.com/teams/improovy/apps) is set up for our [backend-apis pipeline](https://dashboard.heroku.com/pipelines/7f0ccae2-6396-4032-bd65-a005f0ea8741) and [background-job pipeline](https://dashboard.heroku.com/pipelines/c114fa97-4dbb-469c-9368-2cb03d2ce0cc). 

For now, we have our staging and production environments:

Staging backend-api is deployed via a push to Github [main branch](https://github.com/improovy/REST-APIs/tree/main).<br />
Production backend-api is deploy via a push to Github [production branch](https://github.com/improovy/REST-APIs/tree/production).<br />

Staging background-job is deployed via a push to Github [main branch](https://github.com/improovy/background-jobs/tree/main).<br />
Production background-job is deployed via a push to Github [production branch](https://github.com/improovy/background-jobs/tree/production).<br />


# RabbitMQ setup (for background-job)

The background-job service uses RabbitMQ to handle batch jobs. Currently, we use Heroku's CloudAMQP as our RabbitMQ Service can be accessed [here](https://toad.rmq.cloudamqp.com/#/).

# MongoDB 

We use MongoDB as our Database for now. We're planning on moving to DocumentDB in the future for better autoscaling. Here's our [MongoDB account](https://cloud.mongodb.com/v2/63c9759572999f19c593d787#/clusters).