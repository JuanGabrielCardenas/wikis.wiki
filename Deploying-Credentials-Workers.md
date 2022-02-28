#### Deployment type
Cloud - Ansible

### The .env file of this service is located on:
`/ec-settings/workers/jobs/.env`

Production 
------
**Step 1**: These are management by AWS secret Manager.
SECRET NAME: `production/evercheck/licenses/workers` 
stored: us-east-1 (in our main EC AWS account)
If you need more information about this, [please read this guide](https://github.com/cebroker/ec-deployments/wiki/Update-Environment-Variables)

**Step 2**: Go to [ec-deployment](https://github.com/cebroker/ec-deployments) project and within the root folder of the project run this command:

~~~
ansible-playbook playbooks/aws_ec2/main.yml -i production -e app_name=licenses_credentials_worker -t deploy
~~~

**Step 3**: Wait for Ansible to finish.

Demo
--
**Step 1**: These are management by AWS secret Manager.
SECRET NAME: `demo/evercheck/licenses/workers` 
stored: us-east-1 (in our main EC AWS account)
If you need more information about this, [please read this guide](https://github.com/cebroker/ec-deployments/wiki/Update-Environment-Variables)

**Step 2**: Go to [ec-deployment](https://github.com/cebroker/ec-deployments) project and within the root folder of the project run this command:

~~~
ansible-playbook playbooks/aws_ec2/main.yml -i demo -e app_name=licenses_credentials_worker -t deploy
~~~

**Step 3**: Wait for Ansible to finish.

Test
---
**Step 1**: These are management by AWS secret Manager.
SECRET NAME: `test/evercheck/licenses/workers` 
stored: us-east-1 (in our main EC AWS account)
If you need more information about this, [please read this guide](https://github.com/cebroker/ec-deployments/wiki/Update-Environment-Variables)

**Step 2**: Go to [ec-deployment](https://github.com/cebroker/ec-deployments) project and within the root folder of the project run this command:

~~~
ansible-playbook playbooks/aws_ec2/main.yml -i staging -e app_name=licenses_credentials_worker -t deploy
~~~

**Step 3**: Wait for Ansible to finish.

Manual
-------
**Step 1:** Connect via ssh to the test machine like so:
~~~
ssh ec2user@[ip here]
~~~

**Step 2:** Once connected, run the following commands:

- Credential Prehire worker
    ~~~
    cd ec-licenses && sh deploy.sh [environment] workers:credentials-prehire
    ~~~
- Credential Posthire worker
    ~~~
    cd ec-licenses && sh deploy.sh [environment] workers:credentials-posthire
    ~~~
IMPORTANT Replace the placeholder [environment] with the one of these options: staging, demo or production, based on the environment where you are performing the release.

**Step 3:** Type your Github credentials (if needed) and wait for pm2 to reload.