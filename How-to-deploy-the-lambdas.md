

#### Deployment type
Cloud

#### Envars
Install serverless(Please use the node version 12.16): `npm install -g serverless`

Setup serverless with AWS credentials serverless `config credentials --provider aws --key <AWS_KEY> --secret <AWS_SECRET> --overwrite`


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
______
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

