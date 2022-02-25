#### Deployment type
Cloud - Ansible

#### Envars
These are management by AWS secret Manager
SECRET NAME: production/evercheck/exclusions/core-api 
stored: us-east-1 (in our main EC AWS account)
If you need more information about this, [please read this guide](https://github.com/cebroker/ec-deployments/wiki/Update-Environment-Variables)

Production 
------
**Step 1**: Go to [ec-deployment](https://github.com/cebroker/ec-deployments) project and within the root folder of the project run this command:

~~~
ansible-playbook playbooks/aws_ec2/main.yml -i production -e app_name=exclusions_core_api -e branch=main -t deploy
~~~

**Step 2**: Wait for Ansible to finish.

Demo
--
**Step 1**: Go to [ec-deployment](https://github.com/cebroker/ec-deployments) project and within the root folder of the project run this command:

~~~
ansible-playbook playbooks/aws_ec2/main.yml -i demo -e app_name=exclusions_core_api -t deploy
~~~

**Step 2**: Wait for Ansible to finish.

Test
--
**Step 1**: Go to [ec-deployment](https://github.com/cebroker/ec-deployments) project and within the root folder of the project run this command:

~~~
ansible-playbook playbooks/aws_ec2/main.yml -i staging -e app_name=exclusions_core_api -t deploy --vault-id vault_password_staging
~~~

Manual
-------
**Step 1**: Connect via ssh to the test machine like so:
~~~
ssh ec2user@[ip here]
~~~
**Step 2**: Go to the root of the project:
~~~
Go to the root of the project: cd /var/www/ec-exclusions/core-api
~~~
**Step 3**: Execute the following commands:
~~~
git pull
pm2 restart ecosystem.config.js --env [environment]
pm2 save~~~

IMPORTANT Replace the placeholder [environment] with the one of these options: staging, demo or production, based on the environment where you are performing the release.

**Step 3**: Type your Github credentials (if needed) and wait for pm2 to reload.
