# Showcase Team Roadmap
see also the team [Confluence Space](https://apps.nrs.gov.bc.ca/int/confluence/display/SHOWCASE/Common+Service+Showcase+Team)

## Applications in Scope
|Acronym|Name|Type|Vision|Status|
|---|---|---|---|---|
|[GETOK](https://github.com/bcgov/nr-get-token/)|Get Token|Standard Application|Enable Self Service Access to Common Services for Developers|Awaiting NR Security approval of Database Auditing requirements before deployment to PROD|  
|[MSSC](https://github.com/bcgov/nr-messaging-service-showcase/)|Messaging Service|Showcase Application|To display capabilities and provide documentation for implementing|Can send Emails using the INT environment API|   
|[DOMO](https://github.com/bcgov/nr-document-management-showcase/)|Document Management|Showcase Application|To display capabilities and provide documentation for implementing|Current-state Process Documented|  
|[WORG](https://github.com/bcgov/nr-document-generation-showcase/)|Document Generation|Showcase Application|To display capabilities and provide documentation for implementing|Current-state Process Documented|  
|[MSSC-API](https://github.com/bcgov/nr-email-microservice/)|Messaging Service Wrapper|Microservice|Can be deployed as a container in your product to enable sending email, and checking the status|Ready for onboarding to Messaging API V1|
|[DS4PR](https://github.com/bcgov/nr-showcase-devops-tools/)|Deployment Strategy for Pull Requests|Common Component|A common, reusable deployment strategy for pull-request-based pipeline support on Openshift|Component being pull out into its own Repo for re-use across products|   


## [Passed Milestones](Passed-Milestones)
For a description of previously completed work by the Common Service Showcase Team see the [Passed Milestones](Passed-Milestones) page.

## Work in Progress   

### v0.0.5-beta - GETOK - API BETA

- setup a database (using postgresql and [Sequelizejs](http://docs.sequelizejs.com/manual/) for the ORM)  
- track events  
     - who, what, when, change comments  
- store configuration changes  
- show the changes that will be made  
- Track state (Draft, Requested, Deployed Int, Deployed to Test, Deployed to Prod)  
- logic to validate what a user can make changes to (can only change their app)  

### v0.0.6-beta - GETOK - Create Roles and Store users in Database

- check for merge conflicts  
- (possibly) delete the configuration after it goes to prod, or maintain it for rollback (maybe?)  
- user request for GETOK Administrator role
  - submit their IRS URL, RFC URL, Approvers
- IIT approves the request for Administrator role
- User with Administrator role can grant a Developer Role
- Developer role and Application Administrator role can 
  - validate and submit JSON for creating or updating webade configuration using the GETOK_SERVICE client

### v0.0.7-beta - MSSC - V1.1 Messaging Service   
- Attempt to make a version of cmsg-messaging-api that runs on openshift and is backwards compatible to the current version  
- Make the new messaging service operate without need of WebADE  
- make the new messaging service operate without Oracle UMS
- setup the shared Keycloak realm for hosting multiple common service "clients"  
- investigate use of the BC registries delegation  
-   
- 