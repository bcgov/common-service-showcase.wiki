We have BC Gov IDIR accounts that developers can use specifically for running tests that require authentication.
For example: an end-to-end browser-based simulation that automates a user signing into an application secured by Keycloak; or a programmatic processes that connects to the Keycloak API.

The following test IDIR's were issued in June 2020 (expiring March 31 2021):

* CSSTROL1
* CSSTROL2
* CSSTROL3
* CSSTROL4
* CSSTROL5

When a new testing IDIR is used for the first time, the associated password must be changed.
You will also need to associate a unique email address. This can be updated later in the Keycloak console.

To use these IDIR's for testing within tools running on OpenShift, the password can be stored in an OpenShift secret so it is available to the application. 

