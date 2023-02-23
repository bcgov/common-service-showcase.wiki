# Sysdig

This page contains quick notes on setting up Sysdig for your namespace(s). To fully utilize Sysdig, you will want to have a general grasp of how to use PromQL querying.

## References

- [Devhub Sysdig Documentation](https://developer.gov.bc.ca/OpenShift-User-Guide-to-Creating-and-Using-a-Sysdig-Team-for-Monitoring)

## Setup

If your team has not yet visited sysdig yet, make sure they do so first and fully log into their system as they need to exist first before they can be associated to a namespace. Once that is done, for each set of namespaces, you will want to run the following:

```sh
export NAMESPACE_SET=<YOURNAMESPACELICENSEPLATE>

oc process -n $NAMESPACE_SET-tools -f https://raw.githubusercontent.com/wiki/bcgov/common-service-showcase/assets/templates/sysdig-template.yaml -p NAMESPACE_SET=$NAMESPACE_SET -o yaml | oc apply -n $NAMESPACE_SET-tools -f -
```

This should generate two teams named `[NAMESPACE_SET]-sysdigteam` and `[NAMESPACE_SET]-team-persistent-storage`.

*Note: Do not manage your team through the Sysdig interface. You MUST update it through the OCP4 SysdigTeam custom resource manifest!*

## Errata

- Some dashboards will only work under certain contexts, such as PVC monitoring. Make sure you are in the right team if you are unable to get data to populate.
- You will not be able to create dashboards that span across different license plates. While that would be ideal in our case since we manage many projects, it simply is not possible with the current Sysdig platform setup.
- Alerts cannot be generated from heuristic type data (such as `net.request.count`).
