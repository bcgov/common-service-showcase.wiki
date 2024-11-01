## Reference documentation:

- [Using Postgres on OpenShift with Patroni and CrunchyDB](https://developer.gov.bc.ca/docs/default/component/platform-developer-docs/docs/database-and-api-management/postgres-how-to/)
- [Crunchy Postgres for Kubernetes](https://access.crunchydata.com/documentation/postgres-operator/latest)
- [CrunchyDB Helm chart example](https://github.com/CrunchyData/postgres-operator-examples/tree/main/helm/postgres)

## PostreSQL Deployment using Helm Charts

> **Note**:
> References our COMS (Common Object Management Service) project for an example.<br />
> All CI/CD code added to COMS to implement CrunchyDB can be seen [here](https://github.com/bcgov/common-object-management-service/compare/9fcb83e8ce37a810e37cb407f44ac966894881bc...e26ff32685e97335ec9af707808c7d2542df3813)

The `postgrescluster` [Helm Chart](https://github.com/bcgov/common-object-management-service/blob/master/charts/postgres) is a fork of the official [CrunchyData](https://access.crunchydata.com/documentation/postgres-operator/latest/installation/helm) Helm chart example [version: 5.6.0](https://github.com/CrunchyData/postgres-operator-examples/tree/main/helm/postgres). No changes have been made to the `postgres.yaml` PostgresCluster template or the `values.yaml` files. 2 additional templates have been added to our copy of this helm chart repo, that should not need editing, whose values are passed in during deployment:

- secret `pgbackrest-s3-secret.yaml` to store S3 credentials, should you enable postgres data backeups to S3 using pgBackrest
- configMap `postgres-bootstrap-sql-configmap.yaml` containing any psql commands you want to run when crunchyDB initializes (see `databaseInitSQL` value)

Our pipeline installs the main `coms` Helm chart which has the `postgrescluster` Helm chart as a 'local' dependency. Our GitHub Actions-based pipeline uses distinct sets of values for each deployment environment. [more info](https://github.com/bcgov/common-object-management-service/blob/e26ff32685e97335ec9af707808c7d2542df3813/charts/NOTES.md?plain=1#L10)

- in the COMS pipeline we run `helm install..` command in a github action and set the postgrescluster name (eg: `--set postgres.name=postgres-master`). This name is required in the postgres templates and becomes the `name` of the PostgresCluster object.

- In our values we provide a `users` object to create a database and user that our COMS app will use. see [User / Database Management](https://access.crunchydata.com/documentation/postgres-operator/latest/tutorials/basic-setup/user-management) for more details

```yaml
  users:
    - name: app
      databases:
        - app
```

When crunchyDB is installed a secret is created called `postgres-master-pguser-app` that contains postgres credentials that must be referenced in our [COMS deployment template](https://github.com/bcgov/common-object-management-service/blob/921154defa5ba0baa35ed55a4d3436c456017701/charts/coms/templates/deploymentconfig.yaml#L5)

## PR Deployments share the main CrunchyDB in our Dev environment

- PR deployments of COMS deploy a dedicated instance of the COMS app in our DEV environment in OpenShift. To reduce server resources, instead of also deploying an extra instance of CrunchyDB, the GitHub action 'On PR Opened' creates a temporary database and user (both named, eg `pr-123`) in the `master` (main) DEV instance of Postgres, that will get dropped when the PR is merged.

## Memory and CPU Resource Allocation

- CrunchyDB has some very high defaults set by the PGO operator. It is important to override these or re-configure these during your deployment of a crunchyDB cluster. Refer to our [COMS database config](https://github.com/bcgov/common-object-management-service/blob/e26ff32685e97335ec9af707808c7d2542df3813/.github/environments/values.prod.yaml#L35) as an example.

## Backups

Backups are typically done to a PVC mounted to the crunchyDB postgres pods and S3. Our backup configuration for COMS (Prod) is defined in the [environment file](https://github.com/bcgov/common-object-management-service/blob/e26ff32685e97335ec9af707808c7d2542df3813/.github/environments/values.prod.yaml#L114).

### Other backup commands

- Browse backups in PVC:
  - in terminal connected to the repo host. eg: `postgres-master-repo-host-0`
  - go to pvc mount path: `/pgbackrest/repo1`
- manually create a one-off bckup:

```bash
oc annotate -n 1dca6b-dev postgrescluster postgres-master --overwrite \
postgres-operator.crunchydata.com/pgbackrest-backup="$( date '+%F_%H:%M:%S' )"
```

an alternate method is to run the pgBackrest command from the master postgres pod:
`pgbackrest backup --stanza=db --repo=1 --type=full`

- inspect backup configuration in the pgBackrest container
  - from the repo pod (eg `postgres-master-repo-host-0`), in `pgbackrest-config` container
  - check config with: `cat /etc/pgbackrest/conf.d/pgbackrest_instance.conf`

### Other  Postgres stuff

Ref: [connect to postgres master using Port-forward and PSQL](https://access.crunchydata.com/documentation/postgres-operator/latest/quickstart#connect-using-a-port-forward).

- port-forward from local port (15432) to pgBouncer service port 5432. Note: you should port-forward using the name of the **service** (eg: [postgres-master-pgbouncer](https://console.apps.silver.devops.gov.bc.ca/k8s/ns/bb17f9-test/services/postgres-master-pgbouncer))

```bash
oc -n bb17f9-dev port-forward service/postgres-master-pgbouncer <local port eg: 15432>:5432
```

- localhost connection to postgres (using pgbouncer uri). 

```psql
psql 'postgresql://<username>:<password>@postgres-master-pgbouncer.bb17f9-test.svc:5432/app'
```

## Network policies

- ensure there is a network policy to allow connections from all pods within namespace

```yaml
spec:
  podSelector: {}
  ingress:
    - from:
        - podSelector: {}
  policyTypes:
    - Ingress
```

### Backup and Disaster Recovery: Step-by-Step Guide

#### Step 1: Identify Your Repository
You can restore the COMS test and production databases from either:
- **repo1** (backed up on PVC in OpenShift)
- **repo2** (stored in an S3 bucket)

#### Step 2: Update the Helm Chart
To prepare for restoration:
1. Access the corresponding namespace in your environment
2. Modify the Helm chart to enable restoration by setting `enabled` to `true` in the following code:
   - [GitHub Link](https://github.com/bcgov/common-object-management-service/blob/e26ff32685e97335ec9af707808c7d2542df3813/.github/environments/values.test.yaml#L137)

#### Step 3: Configure Restoration Options
In your Helm values file, locate the restoration section and modify it as follows:

```yaml
restore:
  enabled: true  # Set to true to enable restoration
  repoName: repo1 # Change to `repo2` if restoring from S3
  options:
    - --type=time
    - --target="2024-10-28 14:15:11-04"  # Specify your desired timestamp
```

#### Step 4: Run the Helm Upgrade Command
Execute the following Helm command to initiate the restoration:

```bash
helm upgrade --install
  --atomic master common-object-management-service
  --namespace <namespace>
  --repo https://bcgov.github.io/common-object-management-service
  --values ./.github/environments/values.<env>.yaml
  --set image.repository=ghcr.io/bcgov
  --set image.tag=sha-$(git rev-parse --short HEAD)
  --set route.host=coms-<env>-master.apps.silver.devops.gov.bc.ca
  --set postgres.name=postgres-master
  --timeout 15m --wait
```

#### Step 5: Trigger the Restoration
To finalize the restoration process, run the following command to annotate the OpenShift namespace:

```bash
oc annotate -n <namespace> postgrescluster postgres-master --overwrite postgres-operator.crunchydata.com/pgbackrest-restore="$(date)"
```

This will trigger the restore operation using the specified repository and options.

In some database restore scenarios, if the replica pod fails to start successfully, you can try adjusting the number of replicas in the `Postgres-master` YAML file.

**Steps to Modify Replicas:**

1. **Set Replicas to 1**:
   - Update the `replicas` field in the `Postgres-master` configuration to `1`. This allows the primary pod to run without the additional replicas.

   ```yaml
   spec:
     replicas: 1
   ```

2. **Wait for Pods to Decommission**:
   - Monitor the status of the pods to ensure that the failed replicas are fully decommissioned.

3. **Reset Replicas to Original Value**:
   - Once the failed pods have been removed, reset the `replicas` field back to its original value (e.g., `2` or `3`).

   ```yaml
   spec:
     replicas: 2  # or 3, as needed
   ```

Following these steps can help mitigate issues during the recovery process and ensure the primary database instance is operational.

