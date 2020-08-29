We can test our APIs with a useful tool called [Postman](https://www.postman.com/).
Postman allows you to organize your API requests in a 'Collection' that can be run either through the Postman interface or using a command line tool called [Newman](https://learning.postman.com/docs/running-collections/using-newman-cli/command-line-integration-with-newman/).

The [Common Services Postman Collection](https://bcgov.github.io/common-service-showcase/assets/files/common_services_postman_collection.json) contains many of the API requests used by the common services developed by our team.

A collection of API requests can make use of variables (for example GET http://my-endpoint/users/{{uiser_id}}). Variables can be defined in the collection itself, and a Postman [Environment](https://learning.postman.com/docs/sending-requests/managing-environments/). Environment variables allow you to test your APIs in different environments (for example, dev, test, prod) and can be [exported](https://learning.postman.com/docs/getting-started/importing-and-exporting-data/#exporting-environments) for use by the Newman runner.

## Funtional Tests

We can run Postman tests to ensure our API's in production (eg: CHES, CDOGS, etc) are functioning.
This can be done in the following ways:

### Manually, from a developer's workstation:

- Option 1: run a Newman docker container

    The Newman `run` command references the Postman Collection ([exported](https://learning.postman.com/docs/getting-started/importing-and-exporting-data/#exporting-collections) as a JSON file) out of Postman and located either in your local file system or by URL.

  - example 1: run Newman using a remote collection file:
    ```
    docker run -t postman/newman:alpine run https://raw.githubusercontent.com/bcgov/common-hosted-email-service/master/app/tests/postman/postman_collection.json
    ```

    Note: to run the CHES API you will need to provide the Keycloak 'service_client_id' and 'service_client_secret' variables to the collection. These can be defined in the Postman environment template. see [here](https://raw.githubusercontent.com/bcgov/common-hosted-email-service/master/app/tests/postman/example.postman_environment.json) for a an example environment file.

    To provide an accompanying set of environment variables, you reference your exported environment with the -environment flag. This file can also be located on your file system or accessed by URL.

  - example 2: run Newman using a remote collection file (conataining some CHES API requests) and a local environment file:
    ```
    docker run -v C:\my-tests:/etc/newman -t postman/newman:alpine run https://raw.githubusercontent.com/bcgov/common-hosted-email-service/master/app/tests/postman/postman_collection.json --environment="my_environment.json"
    ```
    (The first part of this command mounts a host directory containing your environment file to the required directory on the image)

    See official [docker page](https://hub.docker.com/r/postman/newman/) for more details.

- Option 2: Use the features of the Postman desktop application
  The Postman app includes a tool called 'Runner' that runs your collection (using environment variables already in postman) with one click. you can also set up a 'Monitor' to schedule runs, view results and get alerts. It takes seconds to set up. This is a good option for developers already familiar with Postman. The process runs on Postman's servers but you can specify which region it runs from (eg Canada).

  For more info on using Postman, see: https://learning.postman.com/docs/running-collections/intro-to-collection-runs/

### Running scheduled Postman tests with a container on OpenShift

The following steps will set up a cron job that runs the Newman test on OpenShift.

- Define a variable for the OpenShift namespace where we want to run the Postman tests from:
  ```
  export NAMESPACE=<YOURNAMESPACE>
  ```
  `oc project $NAMESPACE` (switch oc CLI to theat context)

- Create an OpenShift configmap that contains the URL to the Postman collection file we want to run:
  ```
  oc create -n $NAMESPACE configmap newman-config --from-literal=COLLECTION=<URL to your Postman collection file>
  ```

  for example (with ethe CHES API):
  ```
  oc create -n $NAMESPACE configmap newman-config --from-literal=COLLECTION=https://raw.githubusercontent.com/bcgov/common-hosted-email-service/master/app/tests/postman/postman_collection.json
  ```

- Create an OpenShift secret that references your Environment template [exported]((https://learning.postman.com/docs/getting-started/importing-and-exporting-data/#exporting-environments) from Postman. An example template file can be seen [here](https://raw.githubusercontent.com/bcgov/common-hosted-email-service/master/app/tests/postman/example.postman_environment.json).

  ```
  oc create -n $NAMESPACE secret generic newman-environment-secret --from-file=ENVIRONMENT=<file name of your template file>
  ```

- Create the cro job controller that will deploy our newman container on a schedule:
  One way is to use the following OpenShift template.
  - Save the YAML code below to a file called 'cronjob.yaml'
  - convert the yaml to json with this command:
  ```
  oc process -f cronjob.yaml
  ```
  - run the following command to create the cronJob resource:
  ``
  `oc create -f cronjob.json
  ```

  cronjob.yaml

  ```yaml  
  ---
  kind: "Template"
  apiVersion: "v1"
  metadata:
    name: "newman-cronjob-template"
    annotations:
      description: "Scheduled Task to perform a Newman Test"
      tags: "cronjob,Newman,Postman"
  objects:
    - kind: CronJob
      apiVersion: batch/v1beta1
      metadata:
        name: newman
      spec:
        schedule: "0 * */1 * *"  
        successfulJobsHistoryLimit: 1
        failedJobsHistoryLimit: 1
        ConcurrencyPolicy: Forbid
        jobTemplate:
          spec:
            template:
              metadata:
                labels:
                  parent: "cronjob-newman"
              spec:
                containers:
                - name: newman
                  image: postman/newman

                  # add the URL to the collection file as an environemnt variable
                  envFrom:
                    - configMapRef:
                        name: newman-config

                  # A path in the container where the secrets should appear
                  volumeMounts:
                  - name: volume-mount
                    mountPath: "/etc/newman"
                    readOnly: true

                  # run newman command.
                  # COLLECTION is an envirnmentvariable that contains the URL to the collection file
                  # ENVIRONMENT is the filename in the MountPath that corresponds to the ENVIRONMENT key in the 'newman-environment' secret
                  command: ["newman", "run", "$(COLLECTION)", "--environment", "ENVIRONMENT"]

                restartPolicy: Never

                # The 'newman-environment' secret needs to be specified here
                volumes:
                  - name: volume-mount
                    secret:
                      secretName: newman-environment-secret
                      defaultMode: 420
  ```

You should now have a 'newman' pod that runs on your defined schedule.
If your Postman tests all pass the pod run will successfully and show as 'Completed'.
If the test fails, the pod will show with an 'error' status.

Using the schedule in the code above `0 * */1 * *` the cronjob will create a new pod at 1am daily.
You can manually run the cronjob controller with the following code:
```
oc create -n $NAMESPACE job --from=cronjob/newman newman-manual-run
```

all jobs in a cron job can be deleted with:
```
oc delete cronjob/newman
```