
### Testing token validity between clients on the SSO team's new 'Shared' Keycloak realms

This test was done to ensure JWT's can be shared between keycloak clients for LoB applications and our COMS (document management proof of concept) API in the shared sso realm.

Steps for testing:

1. run COMS locally (in auth mode) using keycloak client 'coms' in 'shared' sso realm onestopauth-dev. 
Yu can set up a service client in the shared ream yourself (at: https://bcgov.github.io/sso-requests)

Here is a service client configured for our COMS api:
```
{
  "confidential-port": 0,
  "auth-server-url": "https://dev.oidc.gov.bc.ca/auth",
  "realm": "onestopauth-both",
  "ssl-required": "external",
  "resource": "coms-2839",
  "credentials": {
    "secret": "*****"
  }
}
```

2. run a Line of Business application (LOB) locally.
A sample app to use could be found here: https://github.com/bcgov/keycloak-example-apps


using keycloak client 'coms' in the same shared realm as the COMS api.
client config:
```
{
  "confidential-port": 0,
  "auth-server-url": "https://dev.oidc.gov.bc.ca/auth",
  "realm": "onestopauth-both",
  "ssl-required": "external",
  "public-client": true,
  "resource": "<Lob clientId>"
}
```
note: we can also test using one of our apps (for example the vue-scaffold or CHEFS). In which case we will need two clients in the shared realm. one for the frontend (public) and one that is for the backend (confidential)

We had to modify the way vue-scaffold loads keycloak by addng additional options in the main.js where keycloak is loaded:

```
function loadKeycloak(config) {
  Vue.use(VueKeycloakJs, {
    init: { onLoad: 'check-sso', flow: 'standard', pkceMethod: 'S256'},
    config: { ..
```

3. start the LoB app and log in through the browser via SSO

4.  Copy JWT that was returned from Keycloak (from browser network dev inspector)

5. Use this JWT in an Auth header (type Bearer Token) of a POST /object/ request to the COMS api.
The response from request should be 200, attached files uploaded to S3

6. COMS database created a record in the user table (by parsing the JWT)

So these steps show that JWT's can be shared between service clients on the shared sso realm.
Note: the LoB and COMS need to be in the same realm.
When creating a client you can choose to have your client in one of 4 different realms (depending if you want IDIR, BCeID basic/Business or both and Azure).

If I run the LoB app in a different realm obviously the JWT isn't recognized by COMS.
 


