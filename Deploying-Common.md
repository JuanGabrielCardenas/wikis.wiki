#### Deployment type
Cloud 


Note: these projects need `node version 12`
1. Go to the machine of **ec-merge-accounts**. 
2. Go to the project folder with this command: `cd /var/www`. 
3. Clone [ec-applications](https://github.com/cebroker/ec-applications) repository.

#### Envars
In the folder project, go to the path `ec-applications/queue-manager/hr-support/common`. 
Create `.env` file and complete these values:
```
# Oracle
HR_DB_USER=
HR_DB_PASSWORD=
HR_DB_HOST=
HR_DB_SCHEMA=

# PostHire MySql
POSTHIRE_DB_HOST=
POSTHIRE_DB_NAME=
POSTHIRE_DB_USER=
POSTHIRE_DB_PASSWORD=

# Redis config
REDIS_HOST=
REDIS_PORT=
REDIS_PASSWORD=
REDIS_DB_INDEX=

# Bull config
REMOVE_ON_COMPLETE=true

```