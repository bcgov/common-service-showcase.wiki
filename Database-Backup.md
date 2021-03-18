# Database Backup

Production level databases need some form of automated backup strategy in order to satisfy certain retention and reliability guarantees. One of the ways we can do this is by exporting or dumping a database periodically.

## Table of Contents

- [Resources](#resources)
- [Setup](#setup)
- [Backup](#backup)
  - [Storage Provision](#storage-provision)
    - [OCP3 Backup Provisioning](#ocp3-backup-provisioning)
    - [OCP4 Backup Provisioning](#ocp4-backup-provisioning)
  - [Backup Management](#backup-management)
    - [Network Security Policies](#network-security-policies)
    - [Build](#build)
    - [Deploy](#deploy)
    - [Updating the CronJob](#updating-the-cronjob)
    - [Deleting the CronJob](#deleting-the-cronjob)
    - [Manual Run](#manual-run)
- [Recovery](#recovery)
  - [Acquire Backup](#acquire-backup)
  - [Connect to Remote DB](#connect-to-remote-db)
  - [Wipe Existing DB](#wipe-existing-db)
  - [Restore from Backup](#restore-from-backup)

## Resources

Below are some of the resources that were used in order to achieve our backup strategy:

- [BCDevOps/backup-container](https://github.com/BCDevOps/backup-container)
- [BCDevOps/provision-nfs-apb](https://github.com/BCDevOps/provision-nfs-apb)

## Backup

The main goal is to be able to generate full database snapshot dumps at a regular schedule and store these files in a different location. In order to achieve this, we need an off-cluster space to store exported files, and a scheduled job that will perform the database snapshots.

### Storage Provision

Depending on which cluster environment you are working on (OCP3 Pathfinder or OCP4 Silver), provisioning backup storage will be different.

#### OCP3 Backup Provisioning

One of the ways we can achieve this is by leveraging off-site NFS Storage. In our case, we leverage the BC Gov NFS Storage provisioned service. For full details on how this is provisioned, visit the supporting repository [BCDevOps/provision-nfs-apb](https://github.com/BCDevOps/provision-nfs-apb). For caveats on using NFS storage, check [here](https://github.com/BCDevOps/backup-container#backup-storage-volume).

For each namespace environment that requires NFS Storage, you will need to request a Provisioned Service which will create an NFS Space for us to leverage. This must be done out of band of the backup deployment job because NFS storage is provisioned asynchronously (it takes a few minutes for the request to complete).

##### Requesting NFS Storage

1. Log into the [OpenShift Console](https://console.pathfinder.gov.bc.ca:8443/console/catalog). Under Service Catalog, look for the `BC Gov NFS Storage` entry in the catalog. It should look like the following:

![NFS Storage Tile](images/nfs/nfs-step-1.png)  
**Figure 1 - The Provisioned Service tile for NFS Storage**

This will open up a wizard. On the configuration step as seen below, you will want to select the namespace you want your NFS Storage to be mounted on, and the size of the PVC. At this time, we recommend setting the PVC storage size to 5GB.

![NFS Storage Entry](images/nfs/nfs-step-2.png)  
**Figure 2 - User Entry wizard for NFS Storage**

Once this request has been submitted, it will take a few minutes before the storage is allocated and ready for use.

#### OCP4 Backup Provisioning

On OCP4, backup storage provisioning is much more streamlined. The storage class we will normally be using for backup is called `netapp-file-backup`. More background details can be found [here](https://developer.gov.bc.ca/OCP4-Backup-and-Restore).

If your target namespace does not have a backup PVC yet, run the following [template](assets/templates/backup.pvc.yaml):

``` sh
export NAMESPACE=YOURNAMESPACE

oc process -n $NAMESPACE -f https://raw.githubusercontent.com/wiki/bcgov/nr-get-token/assets/templates/backup.pvc.yaml -p NAMESPACE=$NAMESPACE -o yaml | oc -n $NAMESPACE apply -f -
```

You should expect to see a new PVC with the following pattern in your namespace: `backup-YOURNAMESPACE`.

### Backup Management

For managing the backup operations, we leverage [BCDevOps/backup-container](https://github.com/BCDevOps/backup-container). The backup-container generates database dumps as well as database dump cycling based on a specified retention schedule. It supports two modes of operation: a legacy mode where there is a long-standing deployment which sleeps between job executions, and a CronJob mode which is managed by OpenShift. After evaluating both approaches, we have elected to use the CronJob mode as it is less resource intensive on the OCP platform, needing to have a pod instantiated only when the backup task needs to run.

_Note: At the time of writing, we are currently using version 2.3.1 of the backup-container._

#### Network Security Policies

On OCP4, you will need to ensure that the builder for the backup-postgres image can reach the internet, and that your backup-postgres container is allowed to connect with the Patroni database. To do that, run the following [template](assets/templates/backup.nsp.yaml):

``` sh
export NAMESPACE=YOURNAMESPACE
export INSTANCE=YOURAPPDBINSTANCE

oc process -n $NAMESPACE -f https://raw.githubusercontent.com/wiki/bcgov/nr-get-token/assets/templates/backup.nsp.yaml -p INSTANCE=$INSTANCE -p NAMESPACE=$NAMESPACE -o yaml | oc -n $NAMESPACE apply -f -
```

#### Build

If you haven't already done so, make sure you have set up dockerhub auth credentials in your namespace for the builder. More details can be found [here](https://github.com/BCDevOps/OpenShift4-Migration/issues/51).

In order to run backup-container, this image needs to be built. We can do this by running the following (replacing `YOURNAMESPACE` with the appropriate variables):

``` sh
export NAMESPACE=YOURNAMESPACE
export GIT_REF=2.3.1

oc process -n $NAMESPACE -f https://raw.githubusercontent.com/BCDevOps/backup-container/$GIT_REF/openshift/templates/backup/backup-build.json -p GIT_REF=$GIT_REF -o yaml | oc -n $NAMESPACE apply -f -
```

This will create a new build and imagestream named `backup-postgres` which should be ready in a few minutes.

#### Deploy

Once your NFS PVC has been provisioned and the backup-container image is built, you can then deploy the OpenShift CronJob which will manage your database backups. You can figure out what your NFS PVC is called with the following command:

``` sh
export NAMESPACE=YOURNAMESPACE

oc get -n $NAMESPACE pvc
```

On OCP3. you will be looking for a PVC with StorageClass of `nfs-backup` with a name following the pattern `bk-YOURNAMESPACE-SOMETHING`. On OCP4. you will be looking for a PVC with StorageClass of `netapp-file-backup` with a name following the pattern `backup-YOURNAMESPACE`.

Run the following, updating the export variables as necessary (OCP4 variant):

``` sh
export NAMESPACE=YOURNAMESPACE
export GIT_REF=2.3.1
export PVC=backup-$NAMESPACE
export DBNAME=YOURAPPDBNAME

oc process -n $NAMESPACE -f "https://raw.githubusercontent.com/BCDevOps/backup-container/$GIT_REF/openshift/templates/backup/backup-cronjob.yaml" -p JOB_PERSISTENT_STORAGE_NAME=$PVC -p IMAGE_NAMESPACE=$NAMESPACE -p TAG_NAME=latest -p DATABASE_SERVICE_NAME=patroni-master -p DATABASE_NAME=$DBNAME -p DATABASE_DEPLOYMENT_NAME=patroni-master-secret -p DATABASE_USER_KEY_NAME=app-db-username -p DATABASE_PASSWORD_KEY_NAME=app-db-password -p SCHEDULE="0 8 * * *" -p DAILY_BACKUPS=14 -p WEEKLY_BACKUPS=8 -p MONTHLY_BACKUPS=3 -o yaml | oc -n $NAMESPACE apply -f -
```

Note that for the purposes of our backup retention policy, we have elected to have our CronJob run daily at 1 AM, and we will be keeping 14 daily backups, 8 weekly backups, and 3 monthly backups. This is a continuous rolling window as shown below:

![Rolling Retention Diagram](images/nfs/retention-diagram.jpg)  
**Figure 3 - Rolling Retention Schedule Diagram**

With this schedule, we will be retaining at minimum the state of the database 90 days ago, and at most 119 days ago (4 months, or 120 days minus 1). We will also have more frequent resolution for recent database backups coming from the daily and weekly backups.

#### Updating the CronJob

In the event the CronJob parameters need to be updated, you will not be able to just oc apply and edit the existing CronJob object due to an int32 parsing error. Instead, you will need to know which part of the cronjob manifest you are intending on patching over. For example, if you want to pause/suspend an existing cronjob, you could run the following:

``` sh
export NAMESPACE=YOURNAMESPACE

oc patch -n $NAMESPACE cronjob backup-postgres -p '{"spec":{"suspend":true}}'
```

If you want to resume a paused cronjob, you could run the following:

``` sh
export NAMESPACE=YOURNAMESPACE

oc patch -n $NAMESPACE cronjob backup-postgres -p '{"spec":{"suspend":false}}'
```

If you want to change the cronjob's schedule, you could run the following:

``` sh
export NAMESPACE=YOURNAMESPACE

oc patch -n $NAMESPACE cronjob backup-postgres -p '{"spec":{"schedule":"0 8 * * *"}}'
```

If you wanted to change backup cronjobs across all of the namespaces you manage, you could run the following:

``` sh
oc projects -q | xargs -t -n1 oc patch cronjob backup-postgres -p '{"spec":{"schedule":"0 8 * * *"}}' -n
```

#### Deleting the CronJob

Since there is an int32 parsing error when running `oc apply` on an existing cronjob, you will unfortunately need to delete the existing cronjob first, before redeploying it. After the old cronjob is cleared, re-run the steps in the previous section.

To delete the CronJob object, you can run the following:

``` sh
export NAMESPACE=YOURNAMESPACE

oc delete -n $NAMESPACE cronjob backup-postgres
```

#### Manual Run

Using the schedule `"0 8 * * *"`, the cronjob will run with a new pod at 1 AM daily. However, manual runs can also be done if you're looking to get an immediate snapshot of the state of the database (potentially for auditing or restore/migration operations). You can manually run the cronjob controller with the following:

``` sh
export NAMESPACE=<YOURNAMESPACE>

oc create -n $NAMESPACE job --from=cronjob/backup-postgres "backup-postgres-manual-$(date +%s)"
```

If the backup runs successfully, it will show as 'Completed', and you can inspect the logs.

Make sure to clean up your temporary pod when you are done with the following:

``` sh
export NAMESPACE=<YOURNAMESPACE>

# Note: When there are no jobs to delete, you will get an error for oc delete.
oc get job -n $NAMESPACE -o name | grep -F -e '-manual-' | xargs oc delete -n $NAMESPACE
```

## Recovery

While there exists documentation on how to leverage the backup-container to perform a restore [here](https://github.com/BCDevOps/backup-container#restore), because we are running the backup in cron mode, there will not be any long-running pod containers that you would be able to `oc rsh` into. Because of this, we will need to manually connect to our database and perform the restore procedure ourselves.

### Acquire Backup

If the database in question is being regularly backed up with the backup-container, we can leverage the dump generated by that cronjob to perform the restore. In order to get the backup files, we will need to debug the pod representing the latest run of the cronjob. The following command will figure out which is the most recent pod, and start up a debug instance of it:

``` sh
export NAMESPACE=<YOURNAMESPACE>

oc debug -n $NAMESPACE $(oc get -n $NAMESPACE pods -o name | grep "backup-postgres" | tail -n1)
```

Once your debug pod is running, you can run the command `./backup.sh -l` to list all of the backups available on the mounted backup PVC. Make a note of which directory you want to get - normally you will be looking for the latest one under the `/backups/daily/<DATE>` directory, where DATE represents today in `YYYY-MM-DD` format.

To copy the latest backup folder to your local machine, run the following:

``` sh
export NAMESPACE=<YOURNAMESPACE>

mkdir backups
oc rsync -n $NAMESPACE $(oc get -n $NAMESPACE pods -o name | grep "debug$" | tail -n1 | sed "s|pod/||g"):/backups/daily/$(date +%Y-%m-%d)/ ./backups
```

If the operation was successful, you should see at least one file in the local backups folder with an extension of `.sql.gz`. Make a note of this filename as you will need it later.

### Connect to Remote DB

To wipe and restore the DB, you will need a working connection to your target database by running `oc port-forward`. If you are connecting to a Patroni DB on OpenShift, you can run the following command:

``` sh
export NAMESPACE=<YOURNAMESPACE>
export DBPORT=<YOURDBPORT>

oc -n $NAMESPACE port-forward $(oc -n $NAMESPACE get pods -o name --selector role=master,cluster-name=master) $DBPORT:5432
```

If successful, your local machine will be able to forward any network traffic to `localhost:15432` to the remote Patroni cluster named `master`. The subcommand will auto-select the correct Patroni replica which is serving as the master.

### Wipe Existing DB

Before wiping the database, you must terminate ALL open network connections to the database. You should temporarily drop any dependent client application replica counts to 0. You may need to kill the master Patroni node if there are still residual connections preventing a database drop.

Assuming you have a working connection to your target database, run the following commands to do a hard wipe of the database. **This is a destructive operation: make sure you know what you are doing before proceeding!**

``` sh
export DBHOST=<YOURDBHOST>
export DBPORT=<YOURDBPORT>

export DBNAME=$(oc -n $NAMESPACE get secret patroni-master-secret -o jsonpath='{.data.app-db-name}' | base64 -d)
export DBSUPERUSER=$(oc -n $NAMESPACE get secret patroni-master-secret -o jsonpath='{.data.superuser-username}' | base64 -d)
export DBUSER=$(oc -n $NAMESPACE get secret patroni-master-secret -o jsonpath='{.data.app-db-username}' | base64 -d)
export PGPASSWORD=$(oc -n $NAMESPACE get secret patroni-master-secret -o jsonpath='{.data.superuser-password}' | base64 -d)

psql -h $DBHOST -p $DBPORT -U $DBSUPERUSER -ac "DROP DATABASE $DBNAME;"
psql -h $DBHOST -p $DBPORT -U $DBSUPERUSER -ac "CREATE DATABASE $DBNAME;"
psql -h $DBHOST -p $DBPORT -U $DBSUPERUSER -ac "GRANT ALL ON DATABASE $DBNAME TO $DBUSER;"
```

You can check to see if the database has been reinstantiated correctly with the following command:

``` sh
psql -h $DBHOST -p $DBPORT -U $DBSUPERUSER -ac "\l"
```

### Restore from Backup

Once you have verified you have a fresh and empty database from the previous section, you can leverage your backup file to repopulate the schema and restore your data. The following command will auto-select the latest modified file in your current working directory and use that as the source to restore from.

_Note: The backup generated by backup-container will automatically assign each table to be owned by an app user. For most of our cases, the user will just be called `app`. If you get any errors related to the role `app` not being found, you can either hard redeploy your Patroni cluster, or manually jump into the DB and create the missing user._

_Note 2: If you end up getting an error like `stdin is not a tty` on Windows MINGW64, replace `psql` with `psql.exe` instead ([SO Reference](https://stackoverflow.com/a/44727575))._

_Note 3: `DBPORT` can be any unused port on your system. However, using `15432` is usually a safe bet._

``` sh
export DBHOST=<YOURDBHOST>
export DBPORT=<YOURDBPORT>

export DBNAME=$(oc -n $NAMESPACE get secret patroni-master-secret -o jsonpath='{.data.app-db-name}' | base64 -d)
export DBSUPERUSER=$(oc -n $NAMESPACE get secret patroni-master-secret -o jsonpath='{.data.superuser-username}' | base64 -d)
export DBUSER=$(oc -n $NAMESPACE get secret patroni-master-secret -o jsonpath='{.data.app-db-username}' | base64 -d)
export PGPASSWORD=$(oc -n $NAMESPACE get secret patroni-master-secret -o jsonpath='{.data.superuser-password}' | base64 -d)

gunzip -c $(ls -t | head -n1) | psql -v ON_ERROR_STOP=1 -x -h $DBHOST -p $DBPORT -U $DBSUPERUSER -d $DBNAME
```

You can check to see if the database tables have been restored correctly with the following command:

``` sh
PGPASSWORD=$(oc -n $NAMESPACE get secret patroni-master-secret -o jsonpath='{.data.app-db-password}' | base64 -d) psql -h $DBHOST -p $DBPORT -U $DBUSER -d $DBNAME -c "\d"
```

If you temporarily set your client application replica count to 0, you should revert it back to the original count. Your application should now be functional assuming the database restore was successful.
