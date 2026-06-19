This section of our Wiki documents our configuration of the BC Gov API-Gateway service we use for managing access to our hosted API services.

#### Sections of this page

- [What is the API Gateway](#what-is-gateway)
- [Keycloak Setup](#keycloak-setup)
- [Authorization Profiles](#authorization-profiles)
- [Gateway Service Configuration](#gateway-services)
- [Network Policies with OpenShift](#network-policies)
- [API Services Portal](#api-portal)
- [Saved Configurations](#saved-configurations)

#### External references

- [API Services Portal](https://api.gov.bc.ca/login)
- [Portal Directory API](https://api.gov.bc.ca/ds/api/v2/console/)
- [BC Gov API Services](https://bcgov.github.io/aps-infra-platform/) documentation.

<hr />

### <a name="what-is-gateway"></a>What is the API Gateway?

The API Gateway is powered by [Kong](https://konghq.com/install#kong-community) software and offers authentication, rate-limiting, request IP filtering and more for our APIs. It is part of the API Services Platform provided by a dedicated team (API Program Services - APS) at Connected Services BC. They can be reached on the [Developer Community MS Team](https://bcgov.sharepoint.com/teams/Developercommunity/SitePages/Developer-Community---Channel-directory.aspx), under [API-ProgramServices-operations](https://teams.microsoft.com/l/channel/19:c81bf553c07647cebeb2aeb034ec0d25%40thread.tacv2/API-ProgramServices-operations?groupId=a80418da-c27b-406e-89ab-7695b61924d8&tenantId=6fdb5200-3d0d-4a8a-b036-d3685e359adc).

Included with the platform is the [API Services Portal](https://api.gov.bc.ca/login) and [Portal Directory API](https://api.gov.bc.ca/ds/api/v2/console/) which provides a way to configure our Gateway service and an obnboarding interface for consumers of our hosted APIs (for example [CHES](https://bcgov.github.io/common-service-showcase/services/ches.html) and [CDOGS](https://bcgov.github.io/common-service-showcase/services/cdogs.html)).

Secure consumer access to our API is implemented using the OAUTH client credential grant flow. The API Services Portal provides a user interface for automating the backend keycloak configuration to support this. For more details see the APS Documentation on [Protecting an API with OAuth2 Client Credential Flow](https://bcgov.github.io/aps-infra-platform/guides/tutorial-idp-client-cred-flow/).

<hr />

### <a name="api-portal"></a>API Services Portal

When you first log in to the Portal (<https://api.gov.bc.ca/login>), choose the API Providers Login.
In the top menu you can change to our Namespace `csst1`.
Our team's management tasks can be found from the [main page](https://api.gov.bc.ca/manager/namespaces).

### Namespace Access

See in [Portal](https://api.gov.bc.ca/manager/namespace-access).

This is where we give members of our team access to the Portal interface by clicking the 'Grant User Access' link.
The team member must try to log into the Portal first, before you can find them.
Users with the 'Access.Manage' permission will receive email notifications for Client Access Requests.

<a name="service-account"></a>Service-Accounts can also be configured here. We currently have one service account that has all the permissions. You can create new ones if you need them. Service accounts can be used as basic auth credentials for getting a token (from the [APS token endpoint](https://authz.apps.gov.bc.ca/auth/realms/aps/protocol/openid-connect/token)) to use with the APS Portal API, the GWA CLI and more.

<hr />

### <a name="keycloak-setup"></a>Keycloak Set up

For our Gateway services, we're using our own custom Keycloak realm in the SSO team's gold-tier service.

- realm id: `comsvcauth`
- [Admin console](https://dev.loginproxy.gov.bc.ca/auth/admin/master/console/#/realms/comsvcauth)

For each API we offer through the gateway we need to create a confidential keycloak Client. (For example: [CDOGS](https://dev.loginproxy.gov.bc.ca/auth/admin/master/console/#/realms/comsvcauth/clients/daad8dde-7575-4e7b-9b66-44b61937ec0f) and [CHES](https://dev.loginproxy.gov.bc.ca/auth/admin/master/console/#/realms/comsvcauth/clients/dab734f1-0568-4c71-952d-05c041ea2c48)

See [APS Documentation](https://bcgov.github.io/aps-infra-platform/guides/tutorial-idp-client-cred-flow/#a-prerequisites) for steps on specific configuration of the clients.

We don't currently use any roles of scopes. However we do verify the `aud` claim in the access token. To allow this we need to enable the audience **Client Mapper** at the keyclaok realm level, as decribed in the [section on 'Client Mappers' here](https://bcgov.github.io/aps-infra-platform/guides/tutorial-idp-client-cred-flow/#e-optional-configuration).

### <a name="authorization-profiles"></a>Authorization Profiles

This is where we define how our APIs will be secured, in our case, using the Client Credentials auth flow. Our API consumers must have a Keycloak Client (Client ID and Secret are the credentials) that acts as a 'client' with a Service Account for the Client for our API itself (eg: CDOGS or CHES) that we set up in Keycloak in the previous section above.

our Authorization Profiles can be setup either in the Portal UI or by using the [Portal Directory API](https://api.gov.bc.ca/ds/api/v2/console/#/Authorization%20Profiles/put-issuer). Calls to the Portal Directory API must be authenticated using an access token obtained using a [Service Account](#service-account) for our namespace.

When adding an Authorization Profile using the Portal UI you can do the following:

- choose the 'Client Credential Flow, using Client ID and Secret' option
- Authorization
  - Mode: Automatic
  - We no longer check client claims in the token other than audience. Client Mappers > Audience should set  to the ID of our API Keycloak Client (eg: CDOGS or CHES)
- Environment:
  - Add a dev. test and prod environment
  - idp Issuer URL is like `https://dev.loginproxy.gov.bc.ca/auth/realms/comsvcauth`
  - Client Registration type is `managed`. Here you enter the Client ID and Secret of our API Keycloak Client (eg: CDOGS or CHES)

If you did want to use roles/scopes, as we were previously in CHES, you can configure this in the Portal UI as shown in [this screenshot](https://raw.githubusercontent.com/wiki/bcgov/common-service-showcase/assets/api-gateway/if-using-roles.PNG)

If you need to restore our existing configuration (for Auth Profile 1 and Auth Profile 2) you can use the Portal Directory console and PUT the the JSON in the [Authorization Profile](#saved-configurations) file below.

<hr />

### <a name="gateway-services"></a>Gateway Service Configuration

The **Service** configuration can be created using a command line utility called [GWA](https://github.com/bcgov/gwa-cli/tree/v1.3.1#usage).

**Pre-requisite**: You have a [service account](#service-acount) to use with GWA to connect to your Namespace on the Gateway server.

1. Install [GWA](https://github.com/bcgov/gwa-cli/releases/tag/v1.3.1) utility on your workstation
2. Connect to your namespace from local machine using a service account for your namespace (this creates a .env file in your current Directory):

    ```sh
    gwa init -P --api-version=2 --namespace=<namespace> \
      --client-id=<Client ID found in portal> \
      --client-secret=<Client Secret found in portal>
    ```

3. Craft a Kong configuration file ([see example](https://bcgov.github.io/aps-infra-platform/guides/owner-journey/#3-prepare-configuration)) that defines the service and its routes for each of the endpoints of your API (eg `/email`, `/health`, etc..)

    You can generate this yaml template by parsing our OpenAPI Spec. Although this can be done in one command, I found the interactive mode in GWA preferable.

    **notes:**
    - API spec needs to be JSON
    - GWA didn't seem to find local files.
    - API spec 3.0.2 supported, needs to be valid spec
    - the `route` parameter is the desired url for your api
    - the `service-url` is the target service. In our case it's the OpenShift service serving our node application (found in the OCP console)
    - use interactive mode - `$ gwa new`

    - the following is supposed to work but doesn't currently:

    ```sh
    $ gwa new https://cdogs-spec-online.gov.bc.ca/api/v1/api-spec.json \
      --route-host cdogs-dev.api.gov.bc.ca \
      --service-url cdogs-app-master.2250c5-dev.svc \
      --outfile=cdogs-service-dev.yaml
    ```

    The output yaml file should look like one of the saved Gateway [Service Configurations files](#saved-configurations)

    The process is also documented in the [APS documentation](https://bcgov.github.io/aps-infra-platform/guides/owner-journey/#41-gwa-command-line-recommended)

4. Manually edit the gateway configuration

    The config automatically generated from our API spec is not complete. For example, it does not create configuration for routes to the api spec itself (`/api/v1/docs`) or have the Tag annotations. So typically you will want to make some manual edits to the yaml file before publishing it to Kong (step 5).

5. Publish the gateway configuration

    ```sh
    gwa pg --dry-run cdogs-service-dev.yaml
    ```

6. You can confirm your config was completed by GET all service configurations for our namespace using the [Portal Directory API](https://api.gov.bc.ca/ds/api/v2/console/#/Gateway%20Services/get-gateway-routes). Note: at time of writing response fom APi did not return the plugin configuration on routes.

The Response from the Portal Directory has been saved to a [Gateway Routes](saved-configurations) file.

7. You can verify the routes have been added using cURL request

  ```sh
  curl https://cdogs.api.gov.bc.ca/api/v2/health/headers
  ```

**Note:** The configuration of the Gateway Service can also be done using requests to the Gateway Administration API ([gwa-api Swagger Console](https://gwa.api.gov.bc.ca/docs/)[gwa-api Postman Collection](https://openapi-to-postman.api.gov.bc.ca/?u=https://gwa.api.gov.bc.ca/docs/v2/openapi.yaml))

### <a name="network-policies"></a>Network Policies with OpenShift

Because our APIs are running on OpenShift, we need to create a Network Policy in the namespace for our API app to allow the Gateway's test and prod environments to route traffic to our API. The NSP's can be found in our OpenShift project namespaces (named, for example: 'allow-traffic-from-gateway-to-cdogs-master`)

See a [Network Policy](#saved-configurations) at the bottom of this page as an example.

<hr />

### Products

Each of our APIs (eg CDOGS or CHES) can be thought of as a Product. In configuration terms, a Product is the central entity that links our API Directory entry (dataset) to our Authroization Profile and Gateway Service

Products can be managed in the Portal UI but they are easier to add using the [Portal Directory API](https://api.gov.bc.ca/ds/api/v2/console/#/Products/put-product). GET'ing the config will return our current Product configuration that has been saved to a [Configuration](#saved-configurations) file in the section below

**Note* At the time of writing there was a bug in the Portal where Product environments cannot be made active. The fix was to unlink the service (which technially works) but this seems to impact our API Metrics.
There is a PR to fix it [here]( https://github.com/bcgov/api-services-portal/issues/639) and more background info in this [RocketChat thread](https://chat.developer.gov.bc.ca/channel/aps-ops?msg=Smha2k2f7m53eyLk5).

<hr />

### Datasets

A Dataset can be thought of as metadata about our API that is displayed in the API Directory. It can be PUT and GET using APS [Portal Directory API](https://api.gov.bc.ca/ds/api/v2/console/#/API%20Directory/put-dataset)

Our current Dataset configuration and has been saved to a [Configuration](#saved-configurations) file in the section below

<hr />

### <a name="saved-configurations"></a>Saved Configurations

The following files amount to our Gateway configuration for the CDOGS and CHES APIs.

- [Authorization Profiles](https://raw.githubusercontent.com/wiki/bcgov/common-service-showcase/assets/api-gateway/auth-profiles.json)
- Gateway Service definitions:
  - [CDOGS - Dev](https://raw.githubusercontent.com/wiki/bcgov/common-service-showcase/assets/api-gateway/cdogs-service-dev.yaml)
  - [CDOGS - test](https://raw.githubusercontent.com/wiki/bcgov/common-service-showcase/assets/api-gateway/cdogs-service-test.yaml)
  - [CDOGS - Prod](https://raw.githubusercontent.com/wiki/bcgov/common-service-showcase/assets/api-gateway/cdogs-service-prod.yaml)
  - [CHES - Dev](https://raw.githubusercontent.com/wiki/bcgov/common-service-showcase/assets/api-gateway/ches-service-dev.yaml)
  - [CHES - Test](https://raw.githubusercontent.com/wiki/bcgov/common-service-showcase/assets/api-gateway/ches-service-test.yaml)
  - [CHES - Prod](https://raw.githubusercontent.com/wiki/bcgov/common-service-showcase/assets/api-gateway/ches-service-prod.yaml)
  - [COMS - Dev](https://raw.githubusercontent.com/wiki/bcgov/common-service-showcase/assets/api-gateway/coms-service-dev.yaml)
  - [COMS - Test](https://raw.githubusercontent.com/wiki/bcgov/common-service-showcase/assets/api-gateway/coms-service-test.yaml)
  - [COMS - Prod](https://raw.githubusercontent.com/wiki/bcgov/common-service-showcase/assets/api-gateway/coms-service-prod.yaml)
- [Gateway Routes](https://raw.githubusercontent.com/wiki/bcgov/common-service-showcase/assets/api-gateway/routes.json)
- [OpenShift Network Policy](https://raw.githubusercontent.com/wiki/bcgov/common-service-showcase/assets/api-gateway/network-policy.yaml)
- [Products](https://raw.githubusercontent.com/wiki/bcgov/common-service-showcase/assets/api-gateway/products.json)
- [Datasets](https://raw.githubusercontent.com/wiki/bcgov/common-service-showcase/assets/api-gateway/datasets.json)
