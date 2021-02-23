We can use Fluentd to aggregate logs from other apps in other namespaces.
These are the steps to build and deploy fluentd using openshift templates and CLI commands.
Run these commands with a MINGW64 or Unix command line tool, from inside the directory containing your templates.

OpenShift Templates:

- [Build Config - fluentd.bc.yaml](assets/templates/fluentd.bc.yaml)
- [Config Map - fluent.conf](assets/templates/fluent.conf)
- [Deployment Config - fluentd.dc.yaml](assets/templates/fluentd.dc.yaml)

## Build the fluentd image

``` bash
export APP_NAME=fluentd
export INSTANCE=master
export NAMESPACE=example123-dev

#Create the imagestream:
oc process -n $NAMESPACE -f fluentd.bc.yaml -p INSTANCE=$INSTANCE -o yaml | oc apply -n $NAMESPACE -f -

# start the build:
oc start-build -n $NAMESPACE $APP_NAME-$INSTANCE
```

## Fleuntd Config Map

This configuration of the Fluentd container receives logs from a fluent-bit sidecar that runs on someof our other applications, and outputs error notifications to the Showcase Team's Discord channel.

Create a ConfigMap from the file /fluent.conf
note: config map Key for this file must be named 'fluent.conf'

``` bash
oc create -n $NAMESPACE configmap $APP_NAME-$INSTANCE-config --from-file=fluent.conf
```

### Secure the route to Fluentd (optional)

To receive logs over http using TLS/SSL, un-commented the relevant sections in the DeploymentConfig.
We can store SSL certificate in a secret with this command:

``` bash
oc create -n $NAMESPACE secret generic $APP_NAME-tls --from-file=ca.crt.pem=./certs/ca.crt.pem --from-file=server.crt.pem=./certs/server.crt.pem --from-file=server.key.pem=./private/server.key.pem
```

## Deployment

Create the deployment in OpenShift by referencing the DeploymentConfig template in a local file

``` bash
export HOST_ROUTE=fluentd-csst.apps.silver.devops.gov.bc.ca

oc process -n $NAMESPACE -f fluentd.dc.yaml -p INSTANCE=$INSTANCE -p NAMESPACE=$NAMESPACE -p APP_NAME=$APP_NAME -p HOST_ROUTE=$HOST_ROUTE -o yaml | oc apply -n $NAMESPACE -f -
```
