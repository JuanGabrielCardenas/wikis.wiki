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
- sh deploy.sh (production) workers [To run the workers]
- sh deploy.sh (production|demo|staging) arena [To run the Arena UI]
~~~


3. In the path `ec-applications/queue-manager/hr-support/merge-employees` Run these commands 
```

- sh deploy.sh (production|demo|staging) arena [To run the Arena UI]
```
### Archive licenses 
1. In the folder project, go to the path `ec-applications/queue-manager/hr-support/archive-licenses`. 
2. Create `.env` file and complete these values. 
```
API_PORT=3001
ARENA_APP_PORT=4001
WORKERS_CONCURRENCY=5
WORKERS_ATTEMPTS=4
CRON_EXPRESSION_FIND_EMPLOYEES=
CRON_EXPRESSION_NOTIFICATIONS=
CRON_EXPRESSION_CALCULATE_STATUS=
SLACK_WEBHOOK_URL=
USER_NAME_HISTORY_TBO=
CALCULATE_STATUS_ALL_EMPLOYEES=false

EMPLOYEE_NUMBERS=
EMPLOYER_ID_SOURCE=
EMPLOYER_ID_DESTINATION=
```
3. In the path `ec-applications/queue-manager/hr-support/archive-licenses` Run these commands 
```
- sh deploy.sh (production|demo|staging) workers [To run the workers]
- sh deploy.sh (production|demo|staging) arena [To run the Arena UI]
- sh deploy.sh (production|demo|staging) api [To run the APIs]
```