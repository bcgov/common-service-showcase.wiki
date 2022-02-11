# Keycloak Realms

The Common Service Showcase team currently manages three logical Keycloak realms. Each realm is focused on providing a specific purpose or functionality for user/resource/service management.

## NR Get Token Realm (Natural Resources Get Token)

This realm is used to manage the onboarding process for users to the common services. The [GETOK](https://github.com/bcgov/nr-get-token) application leverages this realm to track and manage users and access to the common services through their registered application service clients.

## Common Service Realm (Yes Authorize My Service)

This realm is used to grant access to all common service APIs that are supported by our team. The GETOK application creates and manages the Service Clients that are stored within this realm. This realm will track the direct service client APIs of the common services, as well as the service clients which "subscribe" to them.

## Showcase Application Realm (nr-showcase)

This realm is used to control authentication and authorization for applications which showcase the capabilities of the common services. This allows a JWT to contain specific roles for multiple common service showcase applications.
  
## Keycloak Environments

| name  | domain                                |
|-------|---------------------------------------|
| Dev   | <https://dev.oidc.gov.bc.ca>          |
| Test  | <https://test.oidc.gov.bc.ca>         |
| Prod  | <https://oidc.gov.bc.ca>              |

## Keycloak Realm Usage

| name     | display name                | acronym  | Console URL (prod)                                                             |
|----------|-----------------------------|----------|--------------------------------------------------------------------------------|
| jbd6rnxw | Yes Authorize My Service    | YAMS     | <https://oidc.gov.bc.ca/auth/admin/jbd6rnxw/console> |
| 98r0z7rz | nr-showcase                 | SHOWCASE | <https://oidc.gov.bc.ca/auth/admin/98r0z7rz/console> |
| vehizw2t | Natural Resources Get Token | GETOK    | <https://oidc.gov.bc.ca/auth/admin/vehizw2t/console> |
| cp1qly2d | Common Services             | CS       | <https://oidc.gov.bc.ca/auth/admin/cp1qly2d/console> |

## Applications

| application | full name                                                                                             |
|-------------|-------------------------------------------------------------------------------------------------------|
| GETOK       | [NR Get Token](https://github.com/bcgov/nr-get-token)                                                 |
| DGRSC       | [Document Generation Showcase](https://github.com/bcgov/document-generation-showcase)                 |
| CHES        | [Common Hosted Email Service](https://github.com/bcgov/common-hosted-email-service)                   |
| CHESS       | [Common Hosted Email Service Showcase](https://github.com/bcgov/common-hosted-email-service-showcase) |
| CDOGS       | [Common Document Generation Service](https://github.com/bcgov/common-document-generation-service)     |

## Client / Realm set-up

An overview of how all our apps talk to all our Keycloak realms.
This documentation is a work in progress.

![Keycloak realm communications](images/authentication/realm_comms_1.jpg)  

![Keycloak realm communications](images/authentication/realm_comms_2.jpg)  

| application | request                       | from                | to                  | keycloak client      | Realm        | role                                                |
|-------------|-------------------------------|---------------------|---------------------|----------------------|--------------|-----------------------------------------------------|
| CHESS       | user actions                  | CHESS (frontend)    | CHESS (backend)     | chess                | Showcase     |                                                     |
| CHESS       | CHES API request              | CHESS (backend)     | CHES API            | CHESS_SERVICE_CLIENT | YAMS         |                                                     |
| CHES        | authenticate CHES API         | CHES                | CHES                | CHES                 | YAMS         | EMAILER                                             |
|             |                               |                     |                     |                      |              |                                                     |
| DGRSC       | user actions                  | DGRSC (frontend)    | DGRSC (frontend)    | dgrsc_frontend       | Showcase     | user                                                |
| DGRSC       | CDOGS API request             | DGRSC (backend)     | CDOGS API           | DGRSC_SERVICE_CLIENT | YAMS         |                                                     |
| CDOGS       | authenticate CDOGS API        | CDOGS               | CDOGS               | CDOGS                | YAMS         | GENERATOR                                           |
|             |                               |                     |                     |                      |              |                                                     |
| GETOK       | user actions                  | GETOK (frontend)    | GETOK API (backend) | getok                | GETOK        |                                                     |
| GETOK       | GETOK API request             | GETOK (frontend)    | GETOK API (backend) | getok                | GETOK        |                                                     |
| GETOK       | manage service clients        | GETOK API (backend) | Keycloak API        | KEYCLOAK_REALM_ADMIN | YAMS         |                                                     |
| GETOK       | authenticate GETOK API        | GETOK               | GETOK API (backend) | GETOK_SERVICE_CLIENT | YAMS         |                                                     |
| GETOK       | manage WebADE service clients | GETOK (frontend)    | WebADE REST API     | GETOK_SERVICE        | n/a (WebADE) | APPLICATION_ADMINISTRATOR (WEBADE_RESR profileRole) |



### Testing token validity between clients on the SSO team's new 'Shared' Keycloak realms

This test was done to ensure JWT's can be shared between keycloak clients for LoB applications and our COMS API in the shared sso realm.

Steps for testing:

1 - run COMS locally (in auth mode) using keycloak client 'coms' in 'shared' sso realm onestopauth-dev. 
Yu can set up a service client in the shared ream yourself (at: https://bcgov.github.io/sso-requests)

Here is a service client configured for our COMS api:
`{`
  `"confidential-port": 0,`
  `"auth-server-url": "https://dev.oidc.gov.bc.ca/auth",`
  `"realm": "onestopauth-both",`
  `"ssl-required": "external",`
  `"resource": "coms-2839",`
  `"credentials": {`
    `"secret": "*****"`
  `}`
`}`

2 - run a Line of Business application (LOB) locally.
A sample app to use could be found here: https://github.com/bcgov/keycloak-example-apps


using keycloak client 'coms' in the same shared realm as the COMS api.
client congig:
`{`
  `"confidential-port": 0,`
  `"auth-server-url": "https://dev.oidc.gov.bc.ca/auth",`
  `"realm": "onestopauth-both",`
  `"ssl-required": "external",`
  `"resource": "<LoB clientId>",`
  `"credentials": {`
    `"secret": "****"`
  `}`
`}`

note: we can also test using one of our apps (for example the vue-scaffold or CHEFS). In which case we will need two clients in the shared realm. one for the frontend (public) and one that is for the backend (confidential)

We had to modify the way vue-scaffold loads keycloak by addng additional options in the main.js where keycloak is loaded:

```
function loadKeycloak(config) {
  Vue.use(VueKeycloakJs, {
    init: { onLoad: 'check-sso', flow: 'standard', pkceMethod: 'S256'},
    config: { ..
```

3 - start the LoB app and log in through the browser via SSO

4 - Copy JWT that was returned from Keycloak (from browser network dev inspector)

5 - Use this JWT in an Auth header (type Bearer Token) of a POST /object/ request to the COMS api.
The response from request should be 200, attached files uploaded to S3

6 - COMS database created a record in the user table (by parsing the JWT)

So these steps show that JWT's can be shared between service clients on the shared sso realm.
Note: the LoB and COMS need to be in the same realm.
When creating a client you can choose to have your client in one of 4 different realms (depending if you want IDIR, BCeID basic/Business or both and Azure).

If I run the LoB app in a different realm obviously the JWT isn't recognized by COMS.
 




