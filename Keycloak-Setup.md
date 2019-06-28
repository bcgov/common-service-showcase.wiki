# Keycloak Setup

We are currently using [Keycloak](https://www.keycloak.org) as our identity and access management provider. Keycloak currently provides us with the option of handling identity logins via BC IDIR, BCeID and GitHub, with BC Service Card support planned in the near future. By using Keycloak, we are able to avoid identity provider specific implementation for authentication and instead rely on standards compliant login and authentication processes.

In order to get an SSO realm to be created on Openshift, please take a look at the following guide on [requesting an SSO realm](https://developer.gov.bc.ca/Authentication-and-Authorization/Requesting-a-SSO-Realm-to-be-created). You should end up with three disccrete keycloak realms upon completetion - one for dev, one for test and one for prod.

## Realm Configuration

Keycloak comes with the identity providers pre-connected and configured for you out of the box. However, further steps are required in order to integrate it with your own applications, as well as some configuration changes to lock down security. The defaults Keycloak provide you are decent, but we can do more to harden security.

### Realm Settings

* **Themes** - You can optionally choose one of the Login Theme templates to make it fit a theme better. For the moment, we are using the `bcgov-v2` theme which shows the user two buttons for login via identity providers.
* **Tokens** - By default, Refresh Token Revocation is turned off. While this is an acceptable practice, we want them to be used as one time tokens in order to minimize the surface area for man in the middle attacks. We recommend turning on `Revoke Refresh Token` and then setting `Refresh Token Max Reuse` to 0. As well, ensure that the `Access Token Lifespan` is set to 5 minutes (should be default) as we would like our issued JWTs to have a short lifecycle. The rest of the settings can continue to use default values as that they already follow general best-practice guidelines.

### Clients

In order to enable your application to use Keycloak SSO, it must first be a registered client with that Keycloak realm. To do this, go to Clients, and then select the Create button near the top right. Then name your `Client ID` and ensure the `Client Protocol` is on openid-connect before saving.

Then visit your newly created client. Look for the `Authorization Enabled` option and ensure it is turned on. We strongly suggest filling in `Valid Redirect URIs` with specific callback urls if possible.

Lastly, visit the Credentials tab and note down the client secret. You will need the secret credential associated with this client for the application.

## User Access Control

In order to do some access control to restricted actions, we use a role-based authorization system. A user is only able to perform a specific action if they have the associated role. In the interim, we have created a one to one binding between a role and a group. A group will have a set of associated roles, and a user can be a member of a group. By virtue of a user being a member of a group, they will automatically inerit all of the roles that a user has. These roles will be represented in the JWT token and the application uses that as the source of truth on whether they are authorized to use it.

### Realm Management

In order to manage the Keycloak realm(s), you will need to visit one of the following endpoint patterns. Don't forget to remember to swap out `YOURREALM` with whatever your realm is called.

| Stage | URL Pattern |
| --- | --- |
| DEV | <https://sso-dev.pathfinder.gov.bc.ca/auth/admin/YOURREALM/console> |
| TEST | <https://sso-test.pathfinder.gov.bc.ca/auth/admin/YOURREALM/console> |
| PROD | <https://sso.pathfinder.gov.bc.ca/auth/admin/YOURREALM/console> |

### Roles

At this time, we have generated a one to one representation of application acronyms with roles. For example, in order to submit an application configuration for the acronym `DOMO`, they must have the `DOMO` role. Roles may be added under the Configure Roles section of the Keycloak admin panel.

### Groups

At this time, we have generated a one to one representation of application acronyms with groups. For example, in order to submit an application configuration for the acronym `DOMO`, the user must be a part of the `DOMO` group. When we create the group, we go into the Role Mappings tab, and ensure that the associated role has been assigned and added into the group.

By virtue of being a member of a group that has the same name as the application acronym in question, the user should be able to submit an application configuration change for the specified application acronym.

## Application Configuration

Once you have your realm set up, you will need to set up your application to leverage Keycloak. While there are many routes, one of the recommended approaches is to use the provided OpenID Connect strategy to handle login and authentication, and then stateless JWT token authorization for protected API endpoint resources.  Before you begin authentication implementation, please ensure you have a working understanding of [Authentication Flow Strategies](Authentication-Strategies), [OAuth2 Flow](oauth2-overview) and [JWT Tokens](JWT-Overview).

In order to ensure there is a way to assert the validity of a JWT token but still keep it relatively easy to parse the payload, we use the RS256 asymmetric signing strategy. This provides us with a strong assertion that a valid JWT has been signed by our Keycloak realm because it was signed by the private key held by Keycloak. In order to verify the signature, we need to make sure that the applications doing the verification are aware of the corresponding public key.

### Public Key insertion

How the public key is handled on the application side depends largely on what language your application is written in, as well as what libraries are leveraging it. For an example on how to encode the public key into a Node.js app using the config library, please take a look at this example [here](https://github.com/bcgov/nr-get-token/tree/master/backend#localjson). For an example on how to insert the public key contents into Openshift as a secret, take a look at [this](https://github.com/bcgov/nr-get-token/tree/master/openshift#secrets) example.

The key thing of note is that when inserting via command line, newlines should not be encoded, but should be visible when invoking the command. This is because the oc cli tool will automatically reinterpret the new lines and serialize them correctly. On the other hand, encoding the value into the config json requires the newlines to be encoded because it does not do any intelligent interpretation.
