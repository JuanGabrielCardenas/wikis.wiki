#### Deployment type
Cloud - Ansible

#### Envars
These are management by AWS secret Manager
SECRET NAME: production/evercheck/licenses/api 
stored: us-east-1 (in our main EC AWS account)
If you need more information about this, [please read this guide](https://github.com/cebroker/ec-deployments/wiki/Update-Environment-Variables)



Production 
------
**Step 1**: Go to [ec-deployment](https://github.com/cebroker/ec-deployments) project and within the root folder of the project run this command:

~~~
ansible-playbook playbooks/aws_ec2/application_deployment.yml -i production -e app_name=settings-api -t deploy
~~~

**Step 2**: Wait for Ansible to finish.

Demo
--
**Step 1**: Go to [ec-deployment](https://github.com/cebroker/ec-deployments) project and within the root folder of the project run this command:

~~~
ansible-playbook playbooks/aws_ec2/application_deployment.yml -i demo -e app_name=settings-api -t deploy
~~~

**Step 2**: Wait for Ansible to finish.

Test
--
**Step 1**: Go to [ec-deployment](https://github.com/cebroker/ec-deployments) project and within the root folder of the project run this command:

~~~
ansible-playbook playbooks/aws_ec2/application_deployment.yml -i staging -e app_name=settings-api -t deploy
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