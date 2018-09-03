# Purpose
This is a Slackbot that uses Amazon Web Services such as AWS Lambda and SES  as well as Requests, Celery and Flask to send email content through to slack as soon as the email arrives.

# Configuring AWS SES and Lambda Settings
Make sure your active SES rule set is configured to receive emails on your desired address and then send them over to our Lambda function.

Our Lambda function will look something like:

    import logging
    import json
    logger = logging.getLogger( )
    logger.setLevel( logging.DEBUG )
    import requests
    
    def email_handler( event, context ):
    
        for r in event['Records']:
            logger.info( 'got event{}'.format(r) )
            r = requests.post( 'YOUR_SERVER_NAME', data = json.dumps( r ) )
            logger.info( r.status_code )
            logger.info( r.content )
            logger.error( 'processing completed' )
            return True

Make sure when you upload them you include all your dependencies, look at: https://docs.aws.amazon.com/lambda/latest/dg/lambda-python-how-to-create-deployment-package.html 
for more information on making your deployment package.

Once your deployment package is zipped and ready to go, you can use awscli to upload it.

We use the `aws create-function` command which takes a bunch of arguments. The ones you need are:

    --function-name YOUR-FUNCTION-NAME (example: ses-slack)
    --region YOUR REGION (example: eu-west-1)
    --zip-file fileb://PATH/FILENAME.zip 
    --runtime python3.6
    --handler NAME-OF-FUNCTION-HANDLER (example: ses_lambda_slack.email_handler)
    --role ROLE-ARN (found under IAM/roles in the aws console)

With our function uploaded and taking our emails from SES itts time to make our slackbot

# Setting up our server.

We first need to create our server.py file and import everything we need.

    import sys
    import logging
    import logging.handlers
    import os
    from flask import request
    from flask import Flask
    from slackclient import SlackClient
    import celery
    import celery.result
    from kombu import Queue, Exchange

These are all the libraries we need for our server file, make sure they are all installed. The main ones we need are the flask, celery and slack imports. 

First we need to define our flask app:

    app = Flask(__name__)

Now we need to tell our server to keep running even when no emails are coming through so we create our first route:

    @app.route('/server_check')
    def haproxy_keep_alive_check():
        return 'OK'

With our server set to run, we now need to specify the host and port number we want our server to run on. To do this we need to create a `local_settings.py` file in our directory.

In this file we can specify where we want our server to run:

    import os
    env = {
         'LISTEN_PORT': 8000,
         'LISTEN_HOST': "0.0.0.0",
    }

With our server set up, its time to create a route that will pick up our incoming payload from AWS Lambda and using requests and send it over for processing using celery.