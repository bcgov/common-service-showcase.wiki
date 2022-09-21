# Common Service Onboarding

This page provides a high-level overview of the onboarding process to the Common Service API's.

## Common Services API's

Get an introduction to each API and Try out the showcase apps, which implement the API, as an example of what they could provide to your business.

| Common Service | Showcase Application |
| --- | --- |
| [Common Hosted Email Service (CHES)](https://bcgov.github.io/common-service-showcase/services/ches.html) | [CHES Showcase (CHESS)](https://chess.apps.silver.devops.gov.bc.ca/app/) |
| [Common Document Generation Service (CDOGS)](https://bcgov.github.io/common-service-showcase/services/cdogs.html) | [Document Generation Showcase (DGRSC)](https://dgrsc.apps.silver.devops.gov.bc.ca/dgrsc/#/) |

## Getting API access

1. Visit [GETOK](https://getok.nrs.gov.bc.ca/app) and login using the button in the header.
2. Click the **Register New App** button and complete the request form with details of your application that will call our API services.  
3. Typically within a few hours, you will be notified about your registration being completed. Start a new GETOK session (log out and log in) to see that you are authorized to configure API access credentials for your application.  
3. Follow the steps in GETOK to generate your credentials for your Dev, Test and Prod environments.  
4. **IMPORTANT:** Securely store your newly created client id and secret.  (For example, in an OpenShift _secret_)  
5. Use this client id and secret as username/password of a Basic Auth header in a request to the corresponding Keycloak realm token endpoint to return a bearer token. This token (a JWT) can be used (in a bearer type Authorization header) in subsequent requests to the Common Service API(s).  
6. Utilize the Postman collection(s) and test data to get familiar with the API usage.  
7. Write REST calls in your application to get a token and call the Common Services.

**Important**: You must consult with OCIO Messaging (the underlying SMTP service provider) before requesting access to CHES through GETOK. Contact OCIO Messaging through the OCIO service desk or IStore (Office Productivity > Consulting Services > Messaging and Collaboration - Consulting) and let them know you plan to use CHES. Requests to CHES API must originate from an IP adress within the BC Government's SpanBC network. If your application is hosted outside of the SpanBC network OCIO may be able to find you an alternate solution. Failure to contact OCIO may affect your access to the CHES service. 