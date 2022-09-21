## Registering new Service Clients or Adding team members

A registration request is received in the Common Services Showcase team shared email inbox.
It will have a subject like 'GETOK Registration for <app> - <username>@idir'

As well as the email, a new Issue will have been created in the [GETOK Issues GitHub page](https://github.com/bcgov/nr-get-token/issues)

If this is a request for a new app (described as an 'acronym' in the GETOK admin flow) then the registrant must also also provided details about their project and ministry.

A CSS team manager needs to be approve the request before it is granted and in the system using the steps shown below.
It is important that the registrant has agreed to the terms of use for our API's, in particular the [Best Practice Guidelines for using CHES](https://github.com/bcgov/common-hosted-email-service/wiki/Best-Practices)

#### Requirements of chosen acronym:
- The acronym represents the client's application or project that is going to call our service. It is helpful if it resembles that entity. For example: 'MINE_PERMITS', 'OLD_GROWTH' or 'PARKING'
- The acronym can also be used in production (so typically not including the word ‘test’ or anything personal)
- The acronym must be less than 16 characters long.


### Steps for Granting the request using the CSS team's admin interface in GETOK
**NOTES:** These steps replace the older manual process using the 'Dev API tool'. A service client is an entity in Keycloak that represents an application that is being granted credentials to use our API

1. Visit the [GETOK Admin page](https://getok.nrs.gov.bc.ca/app/admin) (access to this page requires a Keycloak role assigned to CSS team members only)
2. Check the table of Service Clients for the requested acronym (service client) and whether the requesting user (see sender's email address and IDIR username in the request email) exists already.<br />
If this is a request for a new service client not shown:
    - ensure they have read the guidelines and their use has been approved - as mentioned earlier)
    - ensure the acronym (service client / application name) isn't already in use by a **different** team
3. Use the 'Grant Access' form at the top of the page to register a new service client, or add the requester to an existing service client:
    - Enter the 'Acronym' from the request email (for example: 'PARKING') 
    - Enter the Ministry (required from request email)
    - Enter the IDIR of the person that sent the request email (do not include the '@idir' suffix)
    - Under Comment, enter any message that you want to include in the reply notification that the requester will receive
    - Click the 'Grant Access' button and confirm the details are correct
Submitting this form will set up or add user to a service client and send a confirmation email to the requester.
4. The confirmation email sent back to the requester will be CC'd to the CSS team's shared inbox. Move the confirmation email and original request email into the mailbox folder 'GETOK Registrations Complete'.
4. Close the GitHub issue. Ensure the CSS team have a record of the details of this request
