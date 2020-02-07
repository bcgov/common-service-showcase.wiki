# Common Service Onboarding

This page provides a high-level overview of the onboarding process to the Common Services.

## Common Services

Try out the Showcase Applications which implement the Common Services and preview what these Common Services can provide to your business.

| Common Service | Showcase Application |
| --- | --- |
| [Common Hosted Email Service (CHES)](https://github.com/bcgov/common-hosted-email-service/blob/master/README.md) | [Messaging Service Showcase (MSSC)](https://mssc.pathfinder.gov.bc.ca/mssc/) |
| [Common Document Generation Service (CDOGS)](https://github.com/bcgov/common-document-generation-service/blob/master/README.md) | [Document Generation Showcase (DGRSC)](https://dgrsc.pathfinder.gov.bc.ca/dgrsc) |

## Onboarding

In order to onboard to the Common Services, visit [Get Token (GETOK)](https://getok-master-k8vopl-dev.pathfinder.gov.bc.ca) to get started.

The following onboarding process has been tested and we are looking for feedback to make it even better.

1. A developer on your team must create an account by using their IDIR credentials to Login to [GETOK](https://getok-master-k8vopl-dev.pathfinder.gov.bc.ca)  
    a. Click the _Register New App_ button to send the GETOK an email with your application acronym (short name) and your IDIR account name.  
    b. The GETOK support team will receive your request and confirm that approval to use the NRS Common Services. 
      * The email you receive will be sent using this [Outlook email template](assets/register-reply-email-template.oft).
      * To send the reply in Outlook using this template:
        * click 'Home' in the top menu.
        * select New Items > More Items > Choose Form. 
        * In the Choose Form dialog box, select the Look in dropdown arrow and choose 'User Templates in File System'.
        * Browse for the template file on your local file system and click open.
2. After you are notified about your registration being completed, start a new GetOK session (log out and log in) to see that you are authorized to configure the requested application.  
3. Follow the steps in GETOK to create a client and get credentials.  
4. **IMPORTANT:** Securely store your newly created client id and secret.  For example, create an Openshift secret to store the client's credentials.  
5. Test your client's access to the Common Service API(s).  
6. Utilize the Postman collection(s) and test data to get familiar with the API usage.  
7. Write REST calls in your application to get a token and call the Common Services.
