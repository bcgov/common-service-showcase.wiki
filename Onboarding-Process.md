# Common Service Onboarding

This page provides a high-level overview of the onboarding process to the Common Services.

## Common Services

Try out the Showcase Applications which implement the Common Services and preview what these Common Services can provide to your business.

| Common Service | Showcase Application |
| --- | --- |
| [Common Hosted Email Service (CHES)](https://github.com/bcgov/common-hosted-email-service/blob/master/README.md) | [CHES Showcase (CHESS)](https://chess.apps.silver.devops.gov.bc.ca/app/) |
| [Common Document Generation Service (CDOGS)](https://github.com/bcgov/common-document-generation-service/blob/master/README.md) | [Document Generation Showcase (DGRSC)](https://dgrsc.apps.silver.devops.gov.bc.ca/dgrsc/#/) |

## Onboarding

In order to onboard to the Common Services, visit [Get Token (GETOK)](https://getok.nrs.gov.bc.ca/app) to get started.

The following onboarding process has been tested and we are looking for feedback to make it even better.

1. Visit [GETOK](https://getok.nrs.gov.bc.ca/app) and login using the button in the header.
2. Click the **Register New App** button and complete the request form with details of your application that will call our API services.  
  
3. Typically within a few hours, you will be notified about your registration being completed. Start a new GETOK session (log out and log in) to see that you are authorized to configure API access credentials for your application.  
3. Follow the steps in GETOK to generate your credentials for your Dev, Test and Prod environments.  
4. **IMPORTANT:** Securely store your newly created client id and secret.  (For example, in an OpenShift _secret_)  
5. Use this client id and secret as username/password of a Basic Auth header in a request to the corresponding Keycloak realm token endpoint to return a bearer token. This token (a JWT) can be used (in a bearer type Authorization header) in subsequent requests to the Common Service API(s).  
6. Utilize the Postman collection(s) and test data to get familiar with the API usage.  
7. Write REST calls in your application to get a token and call the Common Services.
