# Useful Commands

This page will list useful commands that are not frequently used.

## Openshift

List all pods you have access to, which node they are on, and group them by namespace

``` sh
oc projects -q | xargs -I {} sh -c 'echo -e "\n{}:" && oc get -n {} pod -o wide 2>/dev/null | grep Running' | awk '{print $1","$7}' | column -t -s ,
```

Remove all pull request image stream tags from a namespace

``` sh
export $NAMESPACE=<NAMESPACE>

oc get imagestreamtag -n $NAMESPACE -o name | grep ':pr-' | sort | sed 's|imagestreamtag.image.openshift.io/||' | xargs oc tag -n $NAMESPACE -d
```

for each namespace, creates empty file <namespace>.yaml, writes all the secrets in there and outputs to current local directory.

``` sh
oc projects -q | xargs -i sh -c 'type NUL > {}.yaml; oc get -n {} secrets -o yaml > {}.yaml'
```

for each namespace, give user a role (where <role> is 'admin','edit' or 'view' and user is azure email address.
```sh
oc projects -q | xargs -i sh -c 'echo -e "\n{}:" && oc adm policy add-role-to-user <role> <user> -n {}'
```

for each namespace, give remove role from a user

```sh
oc projects -q | xargs -i sh -c 'echo -e "\n{}:" && oc adm policy remove-role-from-user <role> <user> -n {}'
```
for more details see: https://docs.developer.gov.bc.ca/grant-user-access-openshift/


## Patroni

Reinitializes Patroni cluster node (interactive)

``` sh
patronictl reinit
```
