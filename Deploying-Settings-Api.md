#### Deployment type
Cloud - Ansible

### The .env file of this service is located on:
`/ec-settings/api/.env`


In this guide, you will find all the necessary steps to perform a deployment of **ECC Core API** to a specific environment. We have to ways to do it, based on how is configured the environment.

Production 
------
**Step 1**: These are management by AWS secret Manager. 
SECRET NAME: `production/evercheck/ec-settings` 
stored: us-east-1 (in our main EC AWS account)
If you need more information about this, [please read this guide](https://github.com/cebroker/ec-deployments/wiki/Update-Environment-Variables)

**Step 2**: Go to [ec-deployment](https://github.com/cebroker/ec-deployments) project and within the root folder of the project run this command:

~~~
ansible-playbook playbooks/aws_ec2/main.yml -i production -e app_name=settings-api -t deploy
~~~

**Step 3**: Wait for Ansible to finish.

Demo
--
**Step 1**: These are management by AWS secret Manager. 
SECRET NAME: `demo/evercheck/ec-settings` 
stored: us-east-1 (in our main EC AWS account)
If you need more information about this, [please read this guide](https://github.com/cebroker/ec-deployments/wiki/Update-Environment-Variables)

**Step 2**: Go to [ec-deployment](https://github.com/cebroker/ec-deployments) project and within the root folder of the project run this command:

~~~
ansible-playbook playbooks/aws_ec2/main.yml -i demo -e app_name=settings-api -t deploy
~~~

**Step 3**: Wait for Ansible to finish.

Test
--
**Step 1**: These are management by AWS secret Manager. 
SECRET NAME: `test/evercheck/ec-settings` 
stored: us-east-1 (in our main EC AWS account)
If you need more information about this, [please read this guide](https://github.com/cebroker/ec-deployments/wiki/Update-Environment-Variables)

**Step 2**: Go to [ec-deployment](https://github.com/cebroker/ec-deployments) project and within the root folder of the project run this command:

~~~
ansible-playbook playbooks/aws_ec2/main.yml -i staging -e app_name=settings-api -t deploy
~~~


Manual
-------
Follow the steps described following:

Login via SSH to the machine
**Step 1**: Go to the root of the project
~~~ 
cd ec-settings
~~~
**Step 2**: Execute the following command 
~~~
sh deploy.sh [environment] api
~~~
IMPORTANT
Replace the placeholder [environment] with the one of these options: staging, demo or production, based on the environment where you are performing the release