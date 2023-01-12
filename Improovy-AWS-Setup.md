# AWS Accounts

All of our AWS Accounts can be accessed via this [URL](https://improovy.awsapps.com/start#/). If you need to be added to the Improovy AWS app, reach out to Thomas Morris to make you a user.

We have multiple accounts, but right now we'll only use `ImproovyAWS`. At some point, we will delete unnecessary accounts especially ones that doesn't give me admin access which can be a major blocker to updating AWS resources appropriately.

# How do we deploy [Subject to change]

Using the IAM Roles [GithubDeploymentRole](https://us-east-1.console.aws.amazon.com/iamv2/home?region=us-east-1#/roles/details/GithubDeploymentRole) and [GitHubCodeDeployRole](https://us-east-1.console.aws.amazon.com/iamv2/home?region=us-east-1#/roles/details/GitHubCodeDeployRole), we've created an [EC2 instance](https://us-east-1.console.aws.amazon.com/ec2/home?region=us-east-1#InstanceDetails:instanceId=i-01b4b5b86e7e054af) which we deploy to.

***NOTE***
You'll need to get the `improovy_background_service_key.pem` file from Thomas Morris in order to gain access to the container via ssh by running:

```bash
ssh -i "improovy_background_service_key.pem" ec2-user@ec2-44-211-248-16.compute-1.amazonaws.com
```

Then go to [AWS Code Deploy](https://us-east-1.console.aws.amazon.com/codesuite/codedeploy/deployments?region=us-east-1&deployments-meta=eyJmIjp7InRleHQiOiIifSwicyI6e30sIm4iOjUwLCJpIjowfQ) and you'll see each deployment.