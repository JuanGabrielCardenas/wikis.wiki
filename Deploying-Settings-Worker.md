#### Deployment type
Cloud - Ansible

### The .env file of this service is located on:
`/ec-settings/workers/jobs/.env`


In this guide, you will find all the necessary steps to perform a deployment of **Settings Worker** to a specific environment. We have to ways to do it, based on how is configured the environment.


Production 
------
**Step 1**: These are management by AWS secret Manager.
SECRET NAME: `production/evercheck/ec-settings` 
stored: us-east-1 (in our main EC AWS account)
If you need more information about this, [please read this guide](https://github.com/cebroker/ec-deployments/wiki/Update-Environment-Variables)

**Step 2**: Go to [ec-deployment](https://github.com/cebroker/ec-deployments) project and within the root folder of the project run this command:

~~~
ansible-playbook playbooks/application_deployment.yml -i production -e app_name=settings-workers -t deploy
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
ansible-playbook playbooks/application_deployment.yml -i demo -e app_name=settings-workers -t deploy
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
ansible-playbook playbooks/application_deployment.yml -i staging -e app_name=settings-workers -t deploy
~~~
**Step 3**: Wait for Ansible to finish.

Manual
-------
Deploy manually
Follow the steps described following:

**Step 1**: Connect via ssh to the test machine like so
~~~
ssh ec2user@[ip here]
~~~

**Step 2**: Execute the following command
~~~
cd ec-settings
sh deploy.sh [environment] workers:checker
sh deploy.sh [environment] workers:migration-email-template
sh deploy.sh [environment] workers:migration-user-notification-group
sh deploy.sh [environment] workers:migration-employer-custom-notification
sh deploy.sh [environment] workers:migration-employer-notification-setting
sh deploy.sh [environment] workers:migration-employer-email-template
~~~

IMPORTANT
Replace the placeholder [environment] with the one of these options: staging, demo or production, based on the environment where you are performing the release