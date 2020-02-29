# Persistent Volume Claim Migration

There may be times when the contents in a [Persistent Volume Claim](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) need to be migrated to a different PVC. Some potential reasons for this include:

- More PVC storage space is required than is currently allocated
- The storage class needs to change for some reason
- The existing PVC no longer satisfies requirements

## High Level Strategy

A PVC migration, regardless of the contents inside the PVC, will generally follow this general strategy:

1. Add any temporary permissive NSP rules to namespace
2. Shut down the service(s) which use the PVC (may not be needed if it is Highly Available)
3. Create a new temporary PVC to hold the data
4. Create a temporary pod which mounts both the source and temporary PVCs
5. Copy the contents of the source to the temporary
6. Kill the temporary pod and the source PVC
7. Regenerate the source PVC with the desired parameters
8. Create a temporary pod which mounts both the source and temporary PVCs
9. Copy the contents of the temporary PVC back to the "source" PVC
10. Kill the temporary pod and the temporary PVC
11. Restore the service(s) which use the source PVC
12. Remove any temporary NSP rules in namespace

In a nutshell, the process is to create a temporary PVC, graft the contents over to it, delete and recreate the PVC in question, and then graft the contents back.
