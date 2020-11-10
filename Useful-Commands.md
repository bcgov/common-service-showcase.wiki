# Useful Commands

This page will list useful commands that are not frequently used.

## Openshift

List all pods you have access to, which node they are on, and group them by namespace

``` sh
oc projects -q | xargs -I {} sh -c 'echo -e "\n{}:" && oc get -n {} pod -o wide 2>/dev/null | grep Running' | awk '{print $1","$7}' | column -t -s ,
```

## Patroni

Reinitializes Patroni cluster

``` sh
patronictl reinit
```
