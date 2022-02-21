

#### Deployment type
Cloud

#### Envars
Install serverless: 
- Please use the node version 12.16
- For serverless user 2.35.0 version

`npm install -g serverless@2.35.0`

Setup serverless with AWS credentials serverless `config credentials --provider aws --key <AWS_KEY> --secret <AWS_SECRET> --overwrite`

- Setting up the secret manager
NOTE: if the secret manager ${environment}/evercheck/custom-notification ALREADY exists then skip this step
~~~
{
  "RATE_SCHEDULER_UTC": "",
  "SETTINGS_URL": "",
  "SETTINGS_API_KEY": "",
  "SETTINGS_API_LIMIT": "",
  "LICENSES_URL": "",
  "LICENSES_API_KEY": "",
  "LICENSES_API_LIMIT": "",
  "USER_PERMISSIONS_URL": "",
  "USER_PERMISSIONS_API_LIMIT": "",
  "TIMEOUT_GET_HTTP": "",
  "MONGO_URL": "",
  "BATCH_EMPLOYEE_PROCESS": "",
  "USER_BATCH_PROCESS": "",
  "QUEUE_URL_SPLIT_ENTITIES": "",
  "QUEUE_URL_GET_ENTITIES_INFO": "",
  "QUEUE_URL_NO_CONSOLIDATED_EMAIL": "",
  "QUEUE_URL_CONSOLIDATED_EMAIL": "",
  "ARN_SQS_SPLIT_ENTITIES": "",
  "ARN_SQS_GET_ENTITIES_INFO": "",
  "ARN_SQS_NO_CONSOLIDATED_EMAIL": "",
  "ARN_SQS_CONSOLIDATED_EMAIL": "",
  "BATCH_SQS_TO_SEND": "",
  "RATE_STATUS_CHECKER_UTC": "",
  "STATUS_CHECKER_LIMIT": "",
  "AWS_BUCKET_NAME": "",
  "AWS_ACCOUNT_REGION": "",
  "AWS_ACCOUNT_ACCESS_KEY": "",
  "AWS_ACCOUNT_SECRET_KEY": "",
  "EMAIL_SENDER_URL": "",
  "EMAIL_SENDER_API_KEY": "",
  "LIMIT_LICENSES": ,
  "TIMEOUT_LAMBDA": "",
  "STATSD_HOST": "",
  "STATSD_PORT": "",
  "STATSD_INSTANCE": ,
  "MONITORING_APP_URL": "",
  "LIMIT_STATUS_APPS": "",
  "RANGE_DATE_SYNC_APP": "",
  "LAMBDAS_CONCURRENCY": "",
  "BATCH_SIZE": "",
  "SYNC_APPS_SLACK_WEBHOOK": "",
  "MAILING_ENABLED": "false",
  "ENABLE_VALIDATE_SYNC_APPS": "",
  "WORKGROUPS_API_URL:"",
  "WORKGROUPS_API_KEY":"",
  "WORKGROUP_API_SECRET":"",
  "ENABLE_API_V2_ENDPOINT": ,
  "EVERCHECK_API_URL": "",
}
~~~
Production 
------
**Step 1**: Pull git repository
~~~
# For example: git checkout test
git checkout ${stage}
git pull
~~~
**Step 2**: Please go to ec-custom-notifications and run
~~~
npm i --save
npm run install
~~~

**Step 3**: Deploy lambdas
~~~
npm run deploy:lambdas:prod
~~~ 

Demo
----
**Step 1**: Pull git repository
~~~
# For example: git checkout test
git checkout demo
git pull
~~~
**Step 2**: Please go to ec-custom-notifications and run
~~~
npm i --save
npm run install
~~~

**Step 3**: Deploy lambdas
~~~
npm run deploy:lambdas:demo
~~~ 

Test
--
**Step 1**: Pull git repository
~~~
# For example: git checkout test
git checkout test
git pull
~~~
**Step 2**: Please go to ec-custom-notifications and run
~~~
npm i --save
npm run install
~~~

**Step 3**: Deploy lambdas
~~~
npm run deploy:lambdas:test
~~~ 

