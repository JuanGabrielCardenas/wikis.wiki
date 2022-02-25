

#### Deployment type
On premises - Ansible

### The .env file of this service is located on:
`/ec-licenses/workers/jobs/.env`

In this guide, you will find all the necessary steps to perform a deployment of **Checker And Migration Workers** to a specific environment. We have to ways to do it, based on how is configured the environment.

Production 
------
**Step 1**: These are management by AWS secret Manager
SECRET NAME: `production/evercheck/licenses/worker` 
stored: us-east-1 (in our main EC AWS account)
If you need more information about this, [please read this guide](https://github.com/cebroker/ec-deployments/wiki/Update-Environment-Variables)

**Step 2**: Go to [ec-deployment](https://github.com/cebroker/ec-deployments) project and within the root folder of the project run this command:

~~~
ansible-playbook playbooks/application_deployment.yml -i production -e app_name=licenses_checker_worker
~~~

**Step 3**: Wait for Ansible to finish.

Demo
--
**Step 1**: These are management by AWS secret Manager
SECRET NAME: `demo/evercheck/licenses/worker` 
stored: us-east-1 (in our main EC AWS account)
If you need more information about this, [please read this guide](https://github.com/cebroker/ec-deployments/wiki/Update-Environment-Variables)

**Step 2**: Go to [ec-deployment](https://github.com/cebroker/ec-deployments) project and within the root folder of the project run this command:

~~~
ansible-playbook playbooks/application_deployment.yml -i demo -e app_name=licenses_checker_worker
~~~

**Step 3**: Wait for Ansible to finish.

Test
--
**Step 1**: These are management by AWS secret Manager
SECRET NAME: `test/evercheck/licenses/worker` 
stored: us-east-1 (in our main EC AWS account)
If you need more information about this, [please read this guide](https://github.com/cebroker/ec-deployments/wiki/Update-Environment-Variables)

**Step 2**: Go to [ec-deployment](https://github.com/cebroker/ec-deployments) project and within the root folder of the project run this command:

~~~
ansible-playbook playbooks/application_deployment.yml -i staging -e app_name=licenses_checker_worker
~~~

**Step 3**: Wait for Ansible to finish.

Manual
-------
**Step 1:** Connect via ssh to the test machine like so:
~~~
ssh ec2user@[ip here]
~~~

**Step 2:** Once connected, run the following commands:

- Employees migration worker
    ~~~
    cd ec-licenses && sh deploy.sh [environment] workers:employees-migration
    ~~~
- License migration worker
    ~~~
    cd ec-licenses && sh deploy.sh [environment] workers:licenses-migration
    ~~~
- Unmonitored migration worker
    ~~~
    cd ec-licenses && sh deploy.sh [environment] workers:unmonitored-migration
    ~~~
- Workgroups migration worker
    ~~~
    cd ec-licenses && sh deploy.sh [environment] workers:workgroups-migration
    ~~~
- Posthire license checker
    ~~~
    cd ec-licenses && sh deploy.sh [environment] workers:posthire-licenses-checker
    ~~~
- Posthire employee checker
    ~~~
    cd ec-licenses && sh deploy.sh [environment] workers:posthire-employees-checker
    ~~~

IMPORTANT Replace the placeholder [environment] with the one of these options: staging, demo or production, based on the environment where you are performing the release.

**Step 3:** Type your Github credentials (if needed) and wait for pm2 to reload.