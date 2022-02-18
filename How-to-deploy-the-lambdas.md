

#### Deployment type
Cloud

#### Envars
Install serverless(Please use the node version 12.16): `npm install -g serverless`

Setup serverless with AWS credentials serverless `config credentials --provider aws --key <AWS_KEY> --secret <AWS_SECRET> --overwrite`


Production 
------
**Step 1**: Go to [ec-deployment](https://github.com/cebroker/ec-deployments) project and within the root folder of the project run this command:

~~~
ansible-playbook playbooks/aws_ec2/main.yml -i production -e app_name=licenses_api -t deploy
~~~

**Step 2**: Wait for Ansible to finish.

Demo
--
**Step 1**: Go to [ec-deployment](https://github.com/cebroker/ec-deployments) project and within the root folder of the project run this command:

~~~
ansible-playbook playbooks/aws_ec2/main.yml -i demo -e app_name=licenses_api -t deploy
~~~

**Step 2**: Wait for Ansible to finish.

Test
--
**Step 1**: Go to [ec-deployment](https://github.com/cebroker/ec-deployments) project and within the root folder of the project run this command:

~~~
ansible-playbook playbooks/aws_ec2/main.yml -i staging -e app_name=licenses_api -t deploy
~~~


Manual
-------
**Step 1**: Connect via ssh to the test machine like so:
~~~
ssh ec2user@[ip here]
~~~
**Step 2**: Once connected, run the following commands:
~~~
cd ec-licenses && sh deploy.sh [environment] api
~~~

IMPORTANT Replace the placeholder [environment] with the one of these options: staging, demo or production, based on the environment where you are performing the release.

**Step 3**: Type your Github credentials (if needed) and wait for pm2 to reload.

