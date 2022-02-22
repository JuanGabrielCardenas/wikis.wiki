#### Deployment type
Cloud 


Note: these projects need `node version 12`
1. Go to the machine of **ec-merge-accounts**. 
2. Go to the project folder with this command: `cd /var/www`. 
3. Clone [ec-applications](https://github.com/cebroker/ec-applications) repository.

#### Envars
In the folder project, go to the path `ec-applications/queue-manager/hr-support/merge-employees`. 
Create `.env` file and complete these values:
```
ARENA_APP_PORT=
GET_EMPLOYEES_CONCURRENCY=
MERGE_LICENSES_CONCURRENCY=
MERGE_DOCUMENTS_CONCURRENCY=
SEND_STATUS_CONCURRENCY= 
ID_EMPLOYER_TARGET=
ID_EMPLOYER_SOURCE_1=
ID_EMPLOYER_SOURCE_2=
NOTIFICATION_BATCH_LIMIT=
SLACK_WEBHOOK_URL=
API_PORT=
ID_UPDATED=

```
Production 
------
**Step 1**: In the path `ec-applications/queue-manager/hr-support/merge-employees` run these commands:

~~~
sh deploy.sh (production) workers [To run the workers]
sh deploy.sh (production) arena [To run the Arena UI]
~~~

Demo 
------
**Step 1**: In the path `ec-applications/queue-manager/hr-support/merge-employees` run these commands:

~~~
sh deploy.sh (demo) workers [To run the workers]
sh deploy.sh (demo) arena [To run the Arena UI]
~~~

Test 
------
**Step 1**: In the path `ec-applications/queue-manager/hr-support/merge-employees` run these commands:

~~~
sh deploy.sh (staging) workers [To run the workers]
sh deploy.sh (staging) arena [To run the Arena UI]
~~~